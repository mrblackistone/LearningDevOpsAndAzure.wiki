<!-- TOC -->

- [Preparation](#preparation)
- [Pipeline Run Sequence](#pipeline-run-sequence)
- [Pipeline Basics](#pipeline-basics)
  - [Variables](#variables)
  - [Parameters](#parameters)
  - [Name](#name)
  - [Triggers, Pull Requests, and Schedules](#triggers-pull-requests-and-schedules)
    - [Continuous integration CI triggers](#continuous-integration-ci-triggers)
    - [Pull request PR triggers](#pull-request-pr-triggers)
    - [Scheduled triggers](#scheduled-triggers)
  - [Pool](#pool)
    - [Self-hosted pool](#self-hosted-pool)
    - [Microsoft-hosted pool](#microsoft-hosted-pool)
  - [Stages](#stages)
    - [Job type: Job](#job-type-job)
    - [Job type: Template](#job-type-template)
    - [Job type: Deployment](#job-type-deployment)
  - [LockBehavior](#lockbehavior)
  - [Resources](#resources)
    - [Builds](#builds)
    - [Containers](#containers)
    - [Packages](#packages)
    - [Pipelines](#pipelines)
    - [Repositories](#repositories)
    - [Webhooks](#webhooks)
- [Advanced Pipelines](#advanced-pipelines)
  - [Variables and Expressions](#variables-and-expressions)
    - [Common built-in variables](#common-built-in-variables)
    - [Comparison functions](#comparison-functions)
    - [Status functions](#status-functions)
  - [Parameters](#parameters)
  - [Conditional logic](#conditional-logic)
    - [If-elseif-else](#if-elseif-else)
    - [Iterating through a collection](#iterating-through-a-collection)
  - [Steps](#steps)
- [Putting It All Together](#putting-it-all-together)
  - [Pipeline Template](#pipeline-template)
  - [Variables Template](#variables-template)
  - [Build Template](#build-template)
  - [Release Template](#release-template)
- [Appendix](#appendix)
  - [Troubleshooting](#troubleshooting)

<!-- /TOC -->

&nbsp; 

# Preparation

1. Download the **Azure Pipelines** extension for VS Code.
2. Download the Azure DevOps Server's YAML schema from https://devops.dosdev.us/SIO/_apis/distributedtask/yamlschema
3. Save it to your user profile.
4. Update your VSCode settings.json with { "azure-pipelines.customSchemaFile": "./path/to/my-schema.json" }
5. After opening a pipeline file, change the file type from YAML to Azure Pipelines (bottom right corner of the VS Code window).

&nbsp; 

# Pipeline Run Sequence

To turn a pipeline into a run, Azure Pipelines goes through several steps in this order:

1. First, expand templates and evaluate template expressions.
2. Next, evaluate dependencies at the stage level to pick the first stage(s) to run.
3. For each stage selected to run, two things happen:
   - All resources used in all jobs are gathered up and validated for authorization to run.
   - Evaluate dependencies at the job level to pick the first job(s) to run.
4. For each job selected to run, expand multi-configs (strategy: matrix or strategy: parallel in YAML) into multiple runtime jobs.
5. For each runtime job, evaluate conditions to decide whether that job is eligible to run.
6. Request an agent for each eligible runtime job.

As runtime jobs complete, Azure Pipelines will see if there are new jobs eligible to run. If so, steps 4 - 6 repeat with the new jobs. Similarly, as stages complete, steps 2 - 6 will be repeated for any new stages.

This ordering helps answer a common question: why can't I use certain variables in my template parameters? Step 1, template expansion, operates solely on the text of the YAML document. Runtime variables don't exist during that step. After step 1, template parameters have been resolved and no longer exist.

It also answers another common issue: why can't I use variables to resolve service connection / environment names? Resources are authorized before a stage can start running, so stage- and job-level variables aren't available. Pipeline-level variables can be used, but only those explicitly included in the pipeline. Variable groups are themselves a resource subject to authorization, so their data is likewise not available when checking resource authorization.

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/runs?view=azure-devops

# Pipeline Basics

1. Optional:  A trigger kicks off a pipeline.
2. Mandatory:  A pipeline has one or more `stages`.
   - `Stages` do not need to be explicitly defined if there is only one of them.
   - `Stages` run in series in the order that they are defined in the template, by default.
   - An exception to this run order is when dependencies using the `dependsOn` property are defined.
   - An empty dependency &mdash; `dependsOn: []` &mdash; causes a stage to run in parallel with the previous stage.
   - A non-empty dependency causes a stage to only run once all dependencies have successfully run, even if that results in it running in parallel with the non-dependency stage defined just above it.
3. Optional:  These `stages` may be impacted by one or more `environments`<sup>1</sup> defined within its job(s).
4. Mandatory:  Each `stage` has one or more `jobs`.
   - `Jobs` can run on one or more agents, or no agent at all (in certain cases).
   - `Jobs` can depend on other `jobs`.
   - `Jobs` run in parallel by default if multiple agents are specified, or if parallel jobs have been purchased.  Otherwise they run in series.  They also run in series where dependencies on each other are specified.
   - `Jobs` have one or more `steps`.
5. `Steps` run in series, and each `step` carries out a specific `task`:
   - Running a script, or...
   - Publishing a build artifact, or...
   - Deploying to an app service, or...
   - Invoking a REST API, etc.

Note 1:  At this time, only Kubernetes and Azure VMs are supported for deployment when using the `environments` option.  However, you may still use `environments` for other purposes, such as configuring pre-deployment approvals.

The simplest pipeline consists of a single job in a single stage, where a separate template file is not used.  In this case the `stages` and `jobs` properties are optional.

Example:
```yaml
steps:
- bash: echo "Hello world"
```

The properties of a pipeline include the following:
```yaml
variables: [ template, group, and/or name ]

parameters: [ parameters ]

name: $(applicationName)-$(Date:yyyyMMdd)$(Rev:.r)

trigger: [ triggerSettings ]

pr: [ pullRequestSettings ]

schedules: [ cronSchedules ]
 
pool: [ poolSettings ]

stages: [ stages ]

lockBehavior: [ lockBehaviorSetting ]

resources: [ resourceTypes ]
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/get-started/key-pipelines-concepts?view=azure-devops

>**IMPORTANT** Normally the order of a block mapping shouldn't matter like it does with a block sequence.  However, Azure DevOps' interpreter will only replace template expressions that reference variables with the correct values if the variables property has been defined earlier (higher) in the template.  As such you should **ALWAYS** declare your `variables` property first in a template, stage, or job.

The following sections cover each of these pipeline properties in more detail...

&nbsp; 

## Variables

The variables property can contain **either** string pairs **or** a variables list.  The variables property can also reference one or more `templates` using the `template` node.  This allows you to re-use external templates.  This capability is available in `variables`, `stages`, `jobs`, and `steps` (as discussed later).

> **REMINDER**: The Variables property of a pipeline, stage, or job should be defined **first**, before all other properties, so its values are available to any template expressions that appear further down.

Using string pairs (not preferred):
```yaml
variables:
  string: string # Name/value pairs.
```

Using a variables list (preferred):
```yaml
variables:
  - template: string   # Required as first property. Path to template file containing variables.
    parameters:        # Parameters to map into the variables template.
      string: string   # Name/value pairs.
  - group: string      # Required as first property. Variable group name.
  - name: string       # Required as first property. Variable name.
    value: string      # Variable value.
    readonly: boolean  # Optional.  Whether a YAML variable is read-only--default is false.  (false,n,no,off,on,true,y,yes)
```

Example:
```yaml
variables:
  - template: ContosoApp/ContosoApp.variables.yaml
    parameters:
      ComponentName: ${{ variables.ComponentName }}
  - group: ContosoApp_Variable_Group
  - name: ComponentName
    value: Core
    readonly: true
```

&nbsp; 

## Parameters

The `parameters` property specifies the runtime parameters passed to a pipeline.  In the root pipeline file, these values can be passed in when the pipeline run is initiated, such as through the Azure DevOps GUI.  In linked template files, values for those parameters are supplied by the parent (calling) template.

The "values" property of a parameter provides "set"-type input validation for *strings*, and cannot be used for objects.  However, the "default" property, which provides a default value, can contain an object if the parameter type is also "object".

Additionally, while a variable can reference a parameter as its value, a parameter cannot reference a variable's value as its default value.  From a logical standpoint, values flow from inputs to parameters to variables and other references.

>**NOTE**: The restriction on the `variables` property that it must appear in a document before the template expressions that reference it **does not apply** to `parameters`.

```yaml
parameters:
  - name: string         # Required as first property. Parameter name.
    displayName: string  # Human-readable name for the parameter.
    type: string         # Parameter type. Required. (boolean,container,containerList,deployment,deploymentList,environment,filePath,job,jobList,number,object,pool,secureFile,serviceConnection,stage,stageList,step,stepList,string)
    default: any         # Default value if none is specified.
    values: [ string ]   # Allowed parameter values.
```

Example:
```yaml
parameters:
  - name: ComponentName
    displayName: Application sub-component
    type: string
    default: Core
    values:
      - Core
      - Networking
      - ETL
  - name: prodStages
    displayName: Main branch deployment stages
    type: object
    default:
      - test
      - staging
      - prod
```

&nbsp; 

## Name

The `name` property can be populated with values found in the variables section or template.  It is meant to serve as a unique identifier for each run of the pipeline.  It is also referred to as the **build number**.  If you do not declare a custom name, Azure DevOps will assign a unique value using a default format (e.g. yyyyMMdd.r or the date plus an incrementing revision number).

```yaml
name: string # Pipeline run number.
```

Example:
```yaml
name: ${{ variables.ApplicationName }}-${{ variables.ApplicationVersion }}-${{ variables.ComponentName }}-${{ variables.ComponentVersion }}-$(Build.SourceBranchName)-$(Date:yyyyMMdd)$(Rev:.r)
```

&nbsp; 

## Triggers, Pull Requests, and Schedules

CI triggers (`triggers`) and pull request triggers (`pr`) are used to automatically initiate runs of a pipeline based on updates to the repository.

Scheduled triggers (`schedules`) are used to automatically initiate runs of a pipeline based on one or more schedules.

<hr> 

### Continuous integration (CI) triggers

These are configured with the `trigger` property of a pipeline, and cause the pipeline to run when a push is made to one of the specified branches of the repository.

Condensed syntax to only declare which branches trigger a run:
```yaml
trigger: [ branchFilter ] # List of branches that trigger a run.
```

Example:
```yaml
trigger:
  - dev
  - main
```

Full syntax:
```yaml
trigger:
  batch: boolean # Whether to batch changes per branch.  (false,n,no,off,on,true,y,yes)
  branches:  # Branch names to include or exclude for triggering a run.
    include: [ branchFilter ] # List of items to include.
    exclude: [ branchFilter ] # List of items to exclude.
  paths:  # File paths to include or exclude for triggering a run.
    include: [ branchFilter ] # List of items to include.
    exclude: [ branchFilter ] # List of items to exclude.
  tags:  # Tag names to include or exclude for triggering a run.
    include: [ branchFilter ] # List of items to include.
    exclude: [ branchFilter ] # List of items to exclude.
```

Example:
```yaml
trigger:
  batch: true
  branches:
    include:
      - dev
      - main
  paths:
    include:
      - ContosoApp/*
    exclude:
      - ContosoApp/README.md
  tags:
    include:
      - refs/tags/{myTagName}
```
To explicitly disable CI triggers:
```yaml
trigger: none
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/trigger?view=azure-pipelines

<hr> 

### Pull request (PR) triggers

These are defined using the `pr` property of a pipeline and cause the pipeline to run when a pull request updates the specified branch(es).  For example, if the 'include' branch filter contains 'main' then pull requests to the main branch will trigger the pipeline.  The version of the pipeline in the source branch is the one that is used.

Shortened syntax to declare which branches trigger a run when a pull request updates them:
```yaml
pr: [ branchFilter ] # List of branches that trigger a run.
```

Full syntax:
```yaml
pr:
  autoCancel: boolean          # Whether to cancel running PR builds when a new commit lands in the branch.  (false,n,no,off,on,true,y,yes)
  branches:                    # Branch names to include or exclude for triggering a run.
    include: [ branchFilter ]  # List of items to include.
    exclude: [ branchFilter ]  # List of items to exclude.
  paths:                       # File paths to include or exclude for triggering a run.
    include: [ branchFilter ]  # List of items to include.
    exclude: [ branchFilter ]  # List of items to exclude.
  drafts: boolean              # Whether to start a run when a draft PR is created.  (false,n,no,off,on,true,y,yes)
```

To explicitly disable pull request triggers:
```yaml
pr: none
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/pr?view=azure-pipelines

<hr> 

### Scheduled triggers

These are defined within the `schedules` property of a pipeline and cause the pipeline to run according to a defined schedule.

```yaml
schedules:
- cron: "0 0 * * *"      # Cron syntax defining a schedule (in this example every day at midnight).
  displayName: string    # Friendly name given to a specific schedule.
  branches:
    include: [ string ]  # Which branches the schedule applies to.
    exclude: [ string ]  # Which branches to exclude from the schedule.
  always: boolean        # Whether to always run the pipeline or only if there have been source code changes since the last successful scheduled run. The default is false.
```

Example:
```yaml
schedules:
  - cron: "0 0 * * *"
    displayName: Every day at midnight
    branches:
      include:
        - dev
        - main
  - cron:  "0 12 * * *"
    displayName: Dev branch every day at noon
    branches:
      include:
        - dev
```

Cron syntax, in order, consists of:
- Minute (0 to 59)
- Hour (0 to 23)
- Day of Month (1 to 31)
- Month of Year (1 to 12)
- Day of Week (0 to 7 where both 0 and 7 refer to Sunday)

In addition to numerical values, schedules can be customized with other characters:
- An asterisk means "every".  So an asterisk in the hour field means "every hour".
- An asterisk followed by a forward slash and a number X means "every X".
   - For example */5 in the minutes field means "every 5 minutes".
- A number followed by a forward slash and another number means "starting on X and every Y".
   - For example 1/3 in the hours field means "starting at 1 a.m. and every two hours thereafter".
- Additional options are available, as well:

| Cron               | Result                                      |
|--------------------|---------------------------------------------|
| `0 12 * * SUN#2`   | "Noon on the second Sunday of every month". |
| `0 12 * * MON-FRI` | "Noon every Monday through Friday".         |
| `0 12 * * 1-5`     | "Noon every Monday through Friday".         |
| `0 12 * * 2,4`     | "Noon every Tuesday and Thursday".          |

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/schedules-cron?view=azure-pipelines

&nbsp; 

## Pool

The `pool` property of a pipeline tells it which build agent pool to use, or which OS in a hosted pool to use.

<hr> 

### Self-hosted pool

- If you have a self-hosted (private) pool, you can simply specify its name.
- `Stages`, `jobs`, and `deployments` can also contain the `pool` property.

Example of specifying a self-hosted pool:

```yaml
pool: Default  # Private pool name
```

With a private pool, you can also specify demands of the pipeline, to ensure it only runs on an agent that has the proper pre-requisites installed:

```yaml
pool:
  name: Default
  demands:
  - myCustomCapability             # exists check for myCustomCapability
  - Agent.Version -equals 2.144.0  # equals check for Agent.Version 2.144.0
```
See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/demands?view=azure-devops&tabs=yaml

<hr> 

### Microsoft-hosted pool

With a Microsoft-hosted pool, you can specify the image type:

```yaml
pool:
  vmImage: ubuntu-latest
```
Default is 'ubuntu-latest' and other valid values include 'macOS-latest' and 'windows-latest'.

You can also specify an the image version:
- vmImage: windows-latest # Same as 2022, as of 25 May 2022
- vmImage: ubuntu-latest # Same as 20.04, as of 25 May 2022
- vmImage: macOS-latest # Same as 11, as of 25 May 2022
- vmImage: windows-2022
- vmImage: windows-2019
- vmImage: ubuntu-22.04
- vmImage: ubuntu-20.04
- vmImage: ubuntu-18.04
- vmImage: macOS-12
- vmImage: macOS-11
- vmImage: macOS-10.15


See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/hosted?view=azure-devops&tabs=yaml#use-a-microsoft-hosted-agent

&nbsp; 

## Stages

- The base (or root) pipeline YAML file must contain a `stages` property if there is more than one `stage`.  If there is only one stage, you can skip it and instead specify a `jobs` property of that single implied stage, and populate it with at least one `job`, `template`, or `deployment` node.
- If there is only one `stage` and that `stage` contains only one `job`, you do not have to specify either of them and can instead simply specify the `steps` property.
- Each node in `stages` can be of type `stage` or `template`.
- Each node in `jobs` can be of type `job`, `template`, or `deployment`.
- Within the `stages` property there is at least one `stage` or `template` node.
   - Each `template` node calls another template that defines a stage and (optionally) passes in values for its parameters.
   - Each `stage` node contains a `jobs` property.
      - The `jobs` property contains one or more `template`, `job`, and/or `deployment` nodes.
         - Each `template` node calls another template that defines a job and (optionally) passes in values for its parameters.
         - Each `job` node contains a `steps` property.
            - The `steps` property contains one or more nodes, each of which may be different from the others depending on what kind of step it is. 
         - Each `deployment` node contains a `strategy` property.
            - The `strategy` property can contain a `runonce`, `canary`, or `rolling` property.
               - The `runonce` property contains a `deploy` property.
                  - The `deploy` property contains a `steps` property.
                     - The `steps` property contains one or more nodes, each of which may be different from the others depending on what kind of step it is. 

Implied single stage with a single job:
```yaml
steps: [ task | script | powershell | pwsh | bash | checkout | download | downloadBuild | getPackage | publish | template | restoreCache | saveCache | reviewApp | template ]

```

Implied single stage with multiple jobs (one of each type):
```yaml
jobs: [ job | deployment | template ]
```

Two or more stages:
```yaml
stages: [ stage | template ]
```

Example of single implied stage with multiple jobs:
```yaml
jobs:
  - job: job1
    steps:
        - step1
        - step2
  - template: anotherJobTemplate.yaml
    parameters:
        param1: 'val1'
        param2:
        - subVal1
        - subVal2
  - deployment: deployment1
```

Example of multiple stages (excluding step properties):
```yaml
stages:
  - stage: firstStage
    jobs:
      - job: job1a
        steps:
          - task: PowerShell@2
          - publish: my_artifact
      - template: jobTemplate.yaml
        parameters:
          param1: 'val1'
          param2:
            - subVal1
            - subVal2
      - deployment: deployment1a
  - stage: secondStage
    jobs:
      - job: job2a
  - template: stageTemplate.yaml
```

<hr> 

### Job type: Job

`Jobs` (either `job` or `deployment` type) are the smallest unit of work that can be **scheduled** to run.  Each job consists of steps that run sequentially, which are the smallest unit of work that can be done overall, but cannot be individually scheduled.

If the primary intent of your job is to deploy your app (as opposed to build or test your app), then you can use a special type of job called a `deployment` job instead (discussed later) by adding a `deployment` node to the `jobs` list.  If you are not deploying, then you should use a `job` node.

A `job` of type "`job`" is meant to carry out a series of `steps` as part of your pipeline, such as building artifacts or conducting tests.

```yaml
jobs:
  - job: string # Required as first property. ID of the job. Valid names may only contain alphanumeric characters and '_' and may not start with a number.
    displayName: string             # Human-readable name for the job.
    dependsOn: string | [ string ]  # Any jobs which must complete before this one
    condition: string               # Evaluate this condition expression to determine whether to run this job.
    continueOnError: string         # Continue running even on failure?.
    timeoutInMinutes: string        # Time to wait for this job to complete before the server kills it.
    cancelTimeoutInMinutes: string  # Time to wait for the job to cancel before forcibly terminating it.
    variables: variables            # Job-specific variables
    strategy: jobStrategy           # Execution strategy for this job
    pool: pool                      # Pool where this job will run
    container: jobContainer         # Container resource name
    services:                       # Container resources to run as a service container.
      string: string                # Name/value pairs.
    workspace:                      # Workspace options on the agent.
      clean: string                 # Which parts of the workspace should be scorched before fetching.  (outputs, resources, all)
    uses:                           # Any resources required by this job that are not already referenced
      repositories: [ string ]      # Repository references
      pools: [ string ]             # Pool references
    steps: [ task | script | powershell | pwsh | bash | checkout | download | downloadBuild | getPackage | publish | template | restoreCache | saveCache | reviewApp ]
    templateContext:                # Job related information passed from a pipeline when extending a template.
```

From:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/jobs-job?view=azure-pipelines

Example (excluding step properties):
```yaml
jobs:
  - job: job2
    displayName: Job Two
    dependsOn: job1
    condition: succeeded()
    variables:
      - name: job2var1
        value: some value
    steps:
      - task: PowerShell@2
      - publish: my_artifact
```

<hr> 

### Job type: Template

A `job` of type "`template`" allows you to call another `template` that contains `jobs` and/or `deployments`.  For instance, you may want to define a template that contains multiple code scanning jobs or steps that are common to all of your pipelines, and allow the current pipeline to reference it.

```yaml
jobs:
  - template: string  # Required as first property. Reference to a template for this deployment.
    parameters:       # Parameters used in a deployment template
      string: string  # Name/value pairs.
```

Example:
```yaml
jobs:
  - template: Shared/CodeScanningJobs.yaml
    parameters:
      branch: $(Build.SourceBranchName)
```

From:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/jobs-template?view=azure-pipelines

<hr> 

### Job type: Deployment

A `job` of type "`deployment`" is meant to deploy your app (as opposed to build or test your app).  The primary difference between a `job` job and a `deployment` job is that a `deployment` has a "strategy" property.  Valid strategies are "runOnce", "rolling", and "canary".
- **runOnce**:  The runOnce deployment strategy rolls out changes by executing each of its steps one time.
- **rolling**:  A rolling deployment replaces instances of the previous version of an application with instances of the new version of the application on a fixed set of virtual machines (rolling set) in each iteration.
- **canary**:  Canary deployment strategy rolls out changes to a small subset of servers.

```yaml
jobs:
  - deployment: string                        # Name of the deployment job. The word "deploy" is a keyword and is unsupported as the deployment name.
    displayName: string                       # Friendly name to display in the UI
    pool:                                     # Not required for virtual machine resources
      name: string                            # Use only global level variables for defining a pool name. Stage/job level variables are not supported to define pool name.
      demands: string | [ string ]
    workspace:
      clean: outputs | resources | all        # What to clean up before the job runs
    dependsOn: string
    condition: string
    continueOnError: boolean                  # 'true' if future jobs should run even if this job fails; defaults to 'false'
    container: containerReference             # Container to run this job inside
    services: { string: string | container }  # Container resources to run as a service container
    timeoutInMinutes: nonEmptyString          # How long to run the job before automatically cancelling
    cancelTimeoutInMinutes: nonEmptyString    # How much time to give 'run always even if cancelled tasks' before killing them
    variables:                                # Several syntaxes, see specific section
    environment: string                       # Target environment name and optionally a resource name to record the deployment history; format: <environment-name>.<resource-name>
    strategy:
      runOnce:                                # Rolling & canary are the other supported strategies
        deploy:
          steps: [ task | script | powershell | pwsh | bash | checkout | download | downloadBuild | getPackage | publish | template | restoreCache | saveCache | reviewApp ]
```

Example:
```yaml
jobs:
  - deployment: Test_AZ_PowerShell_Access
    displayName: Test Azure PowerShell access before deployment
    condition: succeeded()
    strategy:
      runOnce:
        deploy:
          steps:
            - task: AzurePowerShell@5
              inputs:
                ScriptType: InlineScript
                azureSubscription: ServiceConnectionName
                Inline: |
                  Get-AzSubscription
```

From:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/deployment-jobs?view=azure-devops

&nbsp; 

## LockBehavior

The `lockBehavior` property of a pipeline is optional, like all other properties except `stages`, and its default value is `runLatest`.

The `runLatest` setting means that when the pipeline runs, previous runs are canceled and only the most recent is allowed to run.  This is preferred when a pipeline deploys everything in its entirety each time.

If a pipeline updates an application incrementally, with each run updating something different, then you should instead use the `sequential` setting for this pipeline property.  This allows previous runs to complete their updates of some components while the current run can also updates its own set of components.

This property can also be specified within a given `stage`.

```yaml
lockBehavior: runLatest
```
See:  https://docs.microsoft.com/en-us/azure/devops/release-notes/2021/sprint-190-update

&nbsp; 

## Resources

Finally, the `resources` property of a pipeline specifies `builds`, `repositories`, `pipelines`, and other resources that can be used by the pipeline.

```yaml
# 'Resources' specifies builds, repositories, pipelines, and other resources used by the pipeline.
resources:
  builds: [ build ]
  containers: [ container ]
  pipelines: [ pipeline ]
  repositories: [ repository ]
  webhooks: [ webhook ]
  packages: [ package ]
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/resources?view=azure-pipelines

<hr> 

### Builds

The `builds` resource is a list of build resources referenced by the pipeline.  If you have an external CI build system that produces artifacts, you can consume artifacts with a "build" resource.  A build resource can be any external CI systems like Jenkins, TeamCity, CircleCI, and so on.

```yaml
resources:
  builds:
    - build:       string # Required as first property. Alias or name of build artifact.
      type:        string # Required. Name of the artifact type.
      connection:  string # Required. Name of the connection. This connection will be used for all the communication related to this artifact.
      source:      string # Required. Name of the source definition/build/job.
      version:     string #
      branch:      string #
      trigger:     string # When the artifact mentioned in this build resource completes a build, its allowed to trigger this pipeline.  (none,true)
```

Example:
```yaml
resources:
  builds:
    - build: ExternalBuild
      type: Jenkins
      connection: MyJenkinsServer
      source: ExternalJenkinsProject
      trigger: true
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/resources-builds-build?view=azure-pipelines

<hr> 

### Containers

The `containers` resource is a list of container resources referenced by the pipeline. A "container" resource references a container image.

```yaml
resources:
  containers:
    - container: string          # Required as first property. ID for the container.
      image: string              # Required. Container image tag.
      type: string               # Type of the registry like ACR or GCR.
      trigger:                   # none to disable, true to trigger on all image tags, or full syntax (see the following examples).
      endpoint: string           # ID of the service endpoint connecting to a private container registry.
      env:                       # Variables to map into the container's environment
        string: string           # Name/value pairs.
      mapDockerSocket: boolean   # Set this flag to false to force the agent not to setup the /var/run/docker.sock volume on container jobs.  (false,n,no,off,on,true,y,yes)
      options: string            # Options to pass into container host.
      ports: [ string ]          # Ports to expose on the container.
      volumes: [ string ]        # Volumes to mount on the container.
      mountReadOnly:             # Volumes to mount read-only, the default is all false.
        work: boolean            # Mount the work directory as readonly.  (false,n,no,off,on,true,y,yes)
        externals: boolean       # Mount the externals directory as readonly.  (false,n,no,off,on,true,y,yes)
        tools: boolean           # Mount the tools directory as readonly.  (false,n,no,off,on,true,y,yes)
        tasks: boolean           # Mount the tasks directory as readonly.  (false,n,no,off,on,true,y,yes)
      azureSubscription: string  # Azure subscription (ARM service connection) for container registry.
      resourceGroup: string      # Resource group for your ACR.
      registry: string           # Registry for container images.
      repository: string         # Name of the container image repository in ACR.
```

Example:
```yaml
resources:
  containers:
    - container: linux
      image: ubuntu:16.04
    - container: windows
      image: myprivate.azurecr.io/windowsservercore:1803
      endpoint: my_acr_connection
    - container: my_service
      image: my_service:tag
      ports:
      - 8080:80 # bind container port 80 to 8080 on the host machine
      - 6379 # bind container port 6379 to a random available port on the host machine
      volumes:
      - /src/dir:/dst/dir # mount /src/dir on the host into /dst/dir in the container
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/resources-containers-container?view=azure-pipelines

Defining container jobs:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/container-phases?view=azure-devops

<hr> 

### Packages

The `packages` resource is a list of package resources referenced by the pipeline.  You can consume **NuGet** and **npm** _GitHub packages_ as a resource in YAML pipelines. When specifying package resources, set the package as NuGet or npm.

```yaml
packages:
  - package: string     # Required as first property. Alias of package artifact.
    type: string        # Required. Type of the package. Ex - NuGet, NPM etc.
    connection: string  # Required. Name of the connection. This connection will be used for all the communication related to this artifact.
    name: string        # Required. Name of the package.
    version: string     #
    tag: string         #
    trigger: string     # Trigger a new pipeline run when a new version of this package is available.  (none,true)
```

Example:
```yaml
resources:
  packages:
    - package: contoso         # Name of package GitHub npm package
      type: npm
      connection: pat-contoso  # Github service connection name
      name: yourname/contoso 
      version: 7.130.88 
      trigger: true

pool:
  vmImage: ubuntu-latest

steps:
  - getPackage: contoso
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/resources-packages-package?view=azure-pipelines

<hr> 

### Pipelines

The `pipelines` resource is a list of pipeline resources referenced by the pipeline.  If you have an Azure pipeline that produces artifacts, your pipeline can consume the artifacts by defining a pipeline resource. In Azure DevOps Server 2020 and higher, you can also enable pipeline completion triggers using a pipeline resource.

```yaml
pipelines:
  - pipeline: string               # Required as first property. ID of the pipeline resource.
    project: string                # Project for the source; defaults to current project.
    source: string                 # Name of the pipeline that produces the artifact.
    version: string                # The pipeline run number to pick the artifact, defaults to latest pipeline successful across all stages; used only for manual or scheduled triggers.
    branch: string                 # Branch to pick the artifact. Optional; defaults to all branches, used only for manual or scheduled triggers.
    tags: [ string ]               # List of tags required on the pipeline to pickup default artifacts. Optional; used only for manual or scheduled triggers.
    trigger:                       # Specify none to disable, true to include all branches, or use the full syntax as described in the following examples.
      enabled: boolean             # Whether the trigger is enabled; defaults to true..  (false,n,no,off,on,true,y,yes)
      branches:                    # Branch conditions to filter the events, optional; Defaults to all branches.
        include: [ branchFilter ]  # List of branches to include.
        exclude: [ branchFilter ]  # List of branches to exclude.
      stages: [ string ]           # List of stages that when complete will trigger the pipeline.
      tags: [ string ]             # List of tags that when matched will trigger the pipeline.
```

When you define a resource trigger, if its pipeline resource is from the same repo as the current pipeline, triggering follows the same branch and commit on which the event is raised. But if the pipeline resource is from a different repo, the current pipeline is triggered on the branch specified by the Default branch for manual and scheduled builds setting.

Example:
```yaml
resources:
  pipelines:
    - pipeline: source-pipeline
      source: TriggeringPipeline
      trigger: true
    - pipeline: source-pipeline-beta
      source: TriggeringPipelineBeta
      trigger: none
    - pipeline: source-pipeline-with-filters
      source: TriggeringPipelineWithFilters
      trigger:
        branches:
          include:
            - dev
            - main
          exclude:
            - features/*
        tags:
          include:
            - version3
        stages:
          include:
            - build
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/resources-pipelines-pipeline?view=azure-pipelines

Pipeline completion triggers:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/pipeline-triggers?view=azure-devops

Branch considerations for pipeline completion triggers:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/pipeline-triggers?view=azure-devops#branch-considerations

<hr> 

### Repositories

The `repositories` resource is a list of repository resources referenced by the pipeline.  The repository keyword lets you specify an external repository.  Webhooks have filters used to customize the triggers for a webhook event.  If your pipeline has templates in another repository, or if you want to use multi-repo checkout with a repository that requires a service connection, you must let the system know about that repository.

```yaml
resources:
  repositories:
    - repository: string  # Required as first property. ID of the external repository.
      endpoint: string    # ID of the service endpoint connecting to this repository.
      trigger: trigger    # CI trigger for this repository, no CI trigger if skipped (only works for Azure Repos).
      name: string        # string  # repository name (format depends on `type`).
      type: string        # Type of repository: `git`, `github`, `githubenterprise`, and `bitbucket`.
      ref: string         # ref name to use; defaults to 'refs/heads/main'.
```

- If you specify type: git, the name value refers to the name of an Azure Repos Git repository.
   - If your pipeline is in the same Azure DevOps project as the repository, for example a repository named tools, you reference it using name: tools.
   - If your pipeline is in the same Azure DevOps organization as the repository, but in a different Azure DevOps project, for example a project named ToolsProject, you must qualify the repository name with the project name: name: ToolsProject/tools.
- If you specify type: github, the name value is the full name of the GitHub repo and includes the user or organization. An example is name: Microsoft/vscode. GitHub repos require a GitHub service connection for authorization.
- If you specify type: bitbucket, the name value is the full name of the Bitbucket Cloud repo and includes the user or organization. An example is name: MyBitbucket/vscode. Bitbucket Cloud repos require a Bitbucket Cloud service connection for authorization.

Example:
```yaml
resources:
  repositories:
    - repository: common
      type: github
      name: Contoso/CommonTools
      endpoint: MyContosoServiceConnection
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/resources-repositories-repository?view=azure-pipelines

<hr> 

### Webhooks

The `webhooks` resource is a list of webhook resources referenced by the pipeline.  A webhook resource enables you to integrate your pipeline with an external service to automate the workflow.

```yaml
resources:
  webhooks:
    - webhook: string     # Required as first property. Name of the webhook.
      connection: string  # Required. Name of the connection. In case of offline webhook this will be the type of Incoming Webhook otherwise it will be the type of the webhook extension.
      type: string        # Name of the webhook extension. leave this empty if its offline webhook.
      filters: [ path ]
```

Example:
```yaml
resources:
  webhooks:
    - webhook: MyWebhookTrigger        # Webhook alias
      connection: MyWebhookConnection  # Incoming webhook service connection
      filters:
        - path: repositoryName         # JSON path in the payload
          value: maven-releases        # Expected value in the path provided
        - path: action
          value: CREATED
steps:
  - task: PowerShell@2
    inputs:
      targetType: 'inline'
      ### JSON payload data is available in the form of ${{ parameters.<WebhookAlias>.<JSONPath>}}
      script: |
        Write-Host ${{ parameters.MyWebhookTrigger.repositoryName}}
        Write-Host ${{ parameters.MyWebhookTrigger.component.group}}
```

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/resources-webhooks-webhook?view=azure-pipelines

&nbsp; 

# Advanced Pipelines

&nbsp; 

## Variables and Expressions

There are three different types of variable references within a pipeline:

| Type                          | Example                    | Description                                       |
|-------------------------------|----------------------------|---------------------------------------------------|
| Template expressions | `${{ variables.varName }}` | Processed at compile time, before runtime starts. |
| Macro syntax variables        | `$(varName)`               | Processed during runtime before a task runs.      |
| Runtime expressions           | `$[variables.varName]`     | Also processed during runtime but designed for use with conditions and expressions |

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables

Values for specific variable names can be defined in its own variables file:

```yaml
# The "variables" object contains variable names and their values as key: value pairs, indented two spaces.
variables:
  moduleVersion: 1.0
  pipeline: appname
  moduleName: Core
```

Variable values **cannot** be sequences or mappings.

Variables and expressions can be referenced with the following syntax:

```yaml
$(variableName)              # ???
${{ <expression> }}          # Evaluated when YAML is compiled into a plan.
$[ <expression> ]            # Evaluated at runtime.
${{ variables.VarName }}     # Reference a variable from within an expression.
${{ variables['VarName'] }}  # Reference a variable from within an expression.

- task: ...
  condition: <expression>      # Evaluated as a condition for a task.
```

An example of all three:

```yaml
steps:
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: '$(Pipeline.Workspace)'
    ${{ if eq(variables['Build.SourceBranchName'], 'main') }}:
      artifact: 'prod'
    ${{ else }}:
      artifact: 'dev'
    publishLocation: 'pipeline'
```

<hr> 

### Common built-in variables

| Variable                           | Example Result(s)           | Description                 |
|------------------------------------|-----------------------------|-----------------------------|
| Build.StagingDirectory<sup>1</sup> | `c:\agent_work\1\a`         | Purged after each new build |
| Build.BinariesDirectory            | `c:\agent_work\1\b`         |                             |
| Build.SourcesDirectory<sup>2</sup> | `c:\agent_work\1\s`         |                             |
| Build.SourceBranch                 | `refs/heads/master`         |                             |
| Build.SourceBranchName             | `master`                    |                             |
| AGENT_JOBSTATUS<sup>3</sup>        | `Canceled`<br>`Failed`<br>`Succeeded`<br>`SucceededWithIssues` |  |
| System.StageName                   | `dev`                       | Name of the current stage   |
| Agent.BuildDirectory<sup>4</sup>   | `/home/vsts/work/1`

Notes:
1. Also Build.ArtifactStagingDirectory
2. Also Build.Repository.LocalPath and Build.DefaultWorkingDirectory
3. Also Agent.JobStatus, though the version displayed in the table is preferred.
4. Also Pipeline.Workspace

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops&tabs=yaml

<hr> 

### Comparison functions

| function | Example                                                             | Description                                       |
|----------|---------------------------------------------------------------------|---------------------------------------------------|
| eq       | `$[eq(variables['Build.SourceBranch'], 'refs/heads/main')]`         | Returns true if two values are equal              |
| and      | `$[and(variables['isProd'], variables['notDev'])]`                  | Returns true if two values are true               |
| not      | `$[not(eq(variables['Build.SourceBranch'], 'refs/heads/main'))]`    | Reverses the result of an expression              |
| ne       | `$[ne(variables['numberOfWorkers'], 1)]`                            | Returns true of two values are not equal          |
| lt       | `$[lt(variables['numberOfWorkers'], 5)]`                            | Returns true if first value is less than the second value |
| gt       | `$[gt(variables['numberOfWorkers'], 3)]`                            | Returns true if first value is greater than the second value |
| or       | `$[or(variables['deployFirewall'], variables['deployRouteTable'])]` | Returns true if either expression returns true |

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/expressions?view=azure-devops

<hr> 

### Status functions

| function            | Example                    | Description                                                               |
|---------------------|----------------------------|---------------------------------------------------------------------------|
| succeeded()         | `$[ succeeded() ]`         | For a step, returns `true` if job succeeded (even with issues).<br>For a dependsOn for a job, returns `true` if previous job(s) succeeded.<br>For a job, returns `true` if all previous jobs in dependency graph succeeded (at least partially).<br>For a job with job names as arguments, returns `true` if those jobs at least partially succeeded.<br>Evaluates `false` if pipeline is canceled.                                                                       |
| always()            | `$[ always() ]`            | Evaluates `true` always, even if pipeline is canceled.                    |
| canceled()          | `$[ canceled() ]`          | Evaluates `true` if pipeline is canceled.                                 |
| failed()            | `$[ failed() ]`            | For a step, returns `true` if job failed.<br>For a job, returns `true` if any previous job in dependency graph failed.<br>For a job with job names as arguments, returns `true` if any of those jobs failed. |
| succeededOrFailed() | `$[ succeededOrFailed() ]` | Same as always, but evaluates `false` if pipeline is canceled.            |

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/expressions?view=azure-devops

&nbsp; 

## Parameters

YAML pipeline files can each contain a parameters section (block sequence).  Parameters are only available at template parsing time. Parameters are expanded just before the pipeline runs so that values surrounded by ${{ }} are replaced with parameter values. Use variables if you need your values to be more widely available during your pipeline run.

There are times when it may be useful to set parameters to values based on variables. Parameters are expanded early in processing a pipeline run so not all variables will be available.

Typically, the format might look like this:

```yaml
parameters:
- name: parameterName
  type: string
  default: 'A default value'
  displayName: 'A display name'
  values:
    - 'An allowed value'
    - 'Another allowed value'
    - 'A default value'
```

The type can be any one of the following:

| Data type      | Notes                                                                        |
|----------------|------------------------------------------------------------------------------|
| string         | string                                                                       |
| number         | may be restricted to `values:`, otherwise any number-like string is accepted |
| boolean        | `true` or `false`                                                            |
| object         | any YAML structure                                                           |
| step           | a single step                                                                |
| stepList       | sequence of steps                                                            |
| job            | a single job                                                                 |
| jobList        | sequence of jobs                                                             |
| deployment     | a single deployment                                                          |
| deploymentList | sequence of deployments                                                      |
| stage          | a single stage                                                               |
| stageList      | sequence of stages                                                           |

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/runtime-parameters?view=azure-devops&tabs=script

&nbsp; 

## Conditional logic

<hr> 

### If-elseif-else

You can use if-elseif-else to conditionally include something such as a job or step.  Instead of the node you want, instead start with a compile-time expression followed by a colon, where the expression starts with the `if` statement and then your logical evaluation.  If the expression evaluates false, both it and its associated node will be removed.  If the expression evaluates true, it is removed and replaced with its associated node.

For example, the following code is run...

```yaml
variables:
  - name: foo
    value: contoso # triggers elseif condition

pool:
  vmImage: 'ubuntu-latest'

steps:
- script: echo "start"
- ${{ if eq(variables.foo, 'adaptum') }}:
  - script: echo "this is adaptum"
- ${{ elseif eq(variables.foo, 'contoso') }}: # true
  - script: echo "this is contoso"
- ${{ else }}:
  - script: echo "the value is not adaptum or contoso"
```
...and after compilation takes place, the code will look like this for runtime usage:
```yaml
variables:
  - name: foo
    value: contoso # triggers elseif condition

pool:
  vmImage: 'ubuntu-latest'

steps:
- script: echo "start"
- script: echo "this is contoso"
```
Note that all expressions and all nodes associated with false evaluations are removed.  The true expression is replaced with its associated node.

See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/expressions?view=azure-devops

<hr>  

### Iterating through a collection

You can also iterate through a collection, using the following syntax:

```yaml
parameters:
- name: listOfStrings
  type: object
  default:
  - one
  - two

steps:
- ${{ each value in parameters.listOfStrings }}:
  - script: echo ${{ value }}
```
See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/process/expressions?view=azure-devops

&nbsp; 

## Steps

Jobs normally consist of a sequence of steps.  And just like `variables`, `stages`, and `jobs`, these `steps` can reference an external template using the `template` node.  Otherwise, all steps are fundamentally one of two types:  `task` and `checkout`.  All of the other step types listed in the table below are simply shortcuts for various `tasks` found in the <a href="https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/?view=azure-devops">task catalog</a>.

While we list the shortcut task types here, we recommend against their use.  You should instead use the `task` step type to specify the exact task version you want, and to standardize syntax.  Many shortcuts use different property names than the `task` they represent, which can cause confusion.

| Step Type       | Is Shortcut? | Description |
|-----------------|:---------:|-------------|
| `task`          | No        | Fundamental unit of work.  Many types of tasks are available.<br>See: https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/?view=azure-devops |
| `checkout`      | No        | Use checkout to configure how the pipeline checks out source code.<br>See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/steps-checkout?view=azure-pipelines |
| `template`      | No        | You can define a set of steps in one file and use it multiple times in another file. |
| `script`        | Yes       | Runs cmd.exe on Windows and bash on other platforms.<br>Shortcut for the Command Line task.<br>See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/command-line?view=azure-devops&tabs=yaml |
| `powershell`    | Yes       | Shortcut for the PowerShell task.<br>See: https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/powershell?view=azure-devops |
| `pwsh`          | Yes       | The pwsh keyword is a shortcut for the PowerShell task when that task's pwsh value is set to true. |
| `bash`          | Yes       | The bash keyword is a shortcut for the shell script task<br>The task runs a script in Bash on Windows, macOS, and Linux.<br>See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/shell-script?view=azure-devops |
| `download`      | Yes       | The download keyword is a shortcut for the Download Pipeline Artifacts task.<br>See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/download-pipeline-artifact?view=azure-devops |
| `downloadBuild` | Yes       | The downloadBuild step downloads build artifacts.<br>It is a shortcut for the Download Build Artifacts task.<br>See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/download-build-artifacts |  |
| `getPackage`    | Yes       | The getPackage step downloads a package from a package management feed in Azure Artifacts or Azure DevOps Server.<br>The getPackage keyword is a shortcut for the Download Package task.<br>See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/download-package |
| `publish`       | Yes       | The publish keyword publishes (uploads) a file or folder as a pipeline artifact that other jobs and pipelines can consume.<br>The publish keyword is a shortcut for the Publish Pipeline Artifact task.<br>See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/publish-pipeline-artifact |
| `restoreCache`  | Yes       | The restoreCache step restores a cache.<br>The restoreCache keyword is a shortcut for the Cache task.<br>See:  https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/cache |
| `saveCache`     | Yes       | The saveCache step saves a cache.<br>The saveCache keyword is a shortcut for the Cache task. |
| `reviewApp`     | Yes       | The reviewApp step downloads creates a resource dynamically under a deploy phase provider.<br>The reviewApp keyword is a shortcut for the Review App task.<br>See:  https://github.com/microsoft/azure-pipelines-tasks/tree/master/Tasks/ReviewAppV0 |


All `task` steps share a set of common properties:
```yaml
- task: TaskType@version
  condition: string                # Evaluate this condition expression to determine whether to run this task.
  continueOnError: boolean         # Continue running even on failure?.  (false,n,no,off,on,true,y,yes)
  displayName: string              # Human-readable name for the task.
  target:                          # Environment in which to run this task
  enabled: boolean                 # Run this task when the job runs? (false,n,no,off,on,true,y,yes)
  env:                             # Variables to map into the process's environment
    string: string                 # Name/value pairs.
  name: string                     # ID of the step.
  timeoutInMinutes: string         # Time to wait for this task to complete before the server kills it.
  retryCountOnTaskFailure: string  # Number of retries if the task fails.
```

Example:
```yaml
- task: PowerShell@2
  condition: succeeded()
  continueOnError: true
  displayName: Initialization script
  target: dev
  enabled: true
  env:
    BUILD_ALL: false
  name: Init_script
  timeoutInMinutes: 10
  retryCountOnTaskFailure: 2
```

In addition to these shared/common properties, there is an `inputs:` property that allows you to supply additional inputs that are specific to the task type and version.  Since these vary widely, please refer to the <a href="https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/?view=azure-devops">task catalog</a>.

&nbsp; 

# Putting It All Together

&nbsp; 

## Pipeline Template

When the pipeline is initially created and when it is run, its basic definition is read from the pipeline file:

```yaml

# The pipeline definition instructs the build agent to read the variables file to assign certain values to variable names:
variables:
- template: CI.appname.variables.yaml

# The pipeline is given a name, which uses variable values read in from the variables file:
name: CI-Resources-$(moduleName)-$(pipeline)-$(moduleVersion)-$(Date:yyyyMMdd)$(Rev:.r)

# The "trigger" block mapping contains information regarding what triggers the pipeline to run
trigger:
  batch: true  # Batch means to run one time if several commits occur in a short period of time.
  branches:    # Branches that trigger the pipeline to run are listed in the "include" array.
    include:
      - dev
      - main
  paths:       # Paths (folders or files) that have to change to trigger the pipeline are listed in the "include" block sequence.
    include:
      - MultiStagePipelineExample/*
# Path starts at the root of the repository.  No preceding / is needed.

# The "stages" block sequence lists the stages that will run.
# If a stage starts with a boolean-yielding expression, that determines whether it runs at all.
# In this case, no more than one of the two stages will run because each relies on the result of mutually-exclusive variables.
stages:
- ${{ if eq(variables['isDev'], 'true') }}:
  - stage: dev
    # The "jobs" block sequence lists the jobs that will run.
    # If a job starts with a boolean-yielding expression, that determines whether it runs at all.
    # In this case, only one of the two jobs will run because each relies on a different branch of the repo.
    jobs:
      - template: CI.appname.resources.build.yaml  # This job will call a template
        parameters:  # This job will pass in the parameter "stage" who's value is a block sequence containing one node:
          stage:
            - environment: 'dev'  # Each node contains five mappings, that will be referenced in the build template.
              resource: "Resources"
              prevenvironment: null
              staticRg: 'myapp-sta-dev'
              dynamicRg: 'myapp-dyn-dev'
      - template: CI.appname.resources.release.yaml
        parameters:
          stage:
            - environment: 'dev'
              resource: "Resources"
              prevenvironment: null
              staticRg: 'myapp-sta-dev'
              dynamicRg: 'myapp-dyn-dev'
- ${{ if eq(variables['isMain'], 'true') }}:
  - stage: prod
    jobs:
      - template: CI.appname.resources.build.yaml
        parameters:  # This job will pass in the parameter "stage" who's value is a block sequence containing three nodes:
          stage:
            - environment: 'test'
              resource: "Resources"
              prevenvironment: null
              staticRg: 'myapp-sta-test'
              dynamicRg: 'myapp-dyn-test'
            - environment: 'staging'
              resource: "Resources"
              prevenvironment: 'test'
              staticRg: 'myapp-sta-staging'
              dynamicRg: 'myapp-dyn-staging'
            - environment: 'prod'
              resource: "Resources"
              prevenvironment: 'staging'
              staticRg: 'myapp-sta-prod'
              dynamicRg: 'myapp-dyn-prod'
      - template: CI.appname.resources.release.yaml
        parameters:
          stage:
            - environment: 'test'
              resource: "Resources"
              prevenvironment: null
              staticRg: 'myapp-sta-test'
              dynamicRg: 'myapp-dyn-test'
            - environment: 'staging'
              resource: "Resources"
              prevenvironment: 'test'
              staticRg: 'myapp-sta-staging'
              dynamicRg: 'myapp-dyn-staging'
            - environment: 'prod'
              resource: "Resources"
              prevenvironment: 'staging'
              staticRg: 'myapp-sta-prod'
              dynamicRg: 'myapp-dyn-prod'
```

&nbsp; 

## Variables Template

Because our template calls a variables template, we need to ensure that template contains the correct values:

```yaml
variables:
  moduleVersion: 1.0
  pipeline: 'appname'
  moduleName: 'Core'
  resourceType: 'Resources'
  isMain: ${{ eq(variables['Build.SourceBranch'], 'refs/heads/main') }}
  isDev: ${{ eq(variables['Build.SourceBranch'], 'refs/heads/dev') }}
  # Examples of Literals
  someBoolean: ${{ true }}    # Case insensitive, so True or TRUE also works
  someNumber: ${{ -1.2 }}
  someString: ${{ 'a b c' }}  # Only single quotes are valid for strings.
  someVersion: ${{ 1.2.3 }}
  escapeSingleQuotes:  ${{ 'Single ''quotes'' in this string' }}  # Use two single quotes to represent one single quote within a string.
```

&nbsp; 

## Build Template

The called build file is then read by the build agent:

```yaml
parameters:
  stage: []
  moduleName: $(moduleName)

jobs:
  - ${{ each set in parameters.Stage }}:
    - job: 'Build_${{ set.environment }}'
      steps:
      - task: PowerShell@2
        displayName: 'Examples'
        inputs:

          targetType: inline
          script: |
                  param ( $Environment )
                  Write-Host "One way to access a variable: ${{ variables.MyVar }} "
                  Write-Host "One way to access a variable: ${{ variables['myVar'] }} "
                  Write-Host "Environment is $Environment"
          arguments: >
            -Environment "${{ set.environment }}"
        enabled: true

      - task: CopyFiles@2
        displayName: 'Stage Files for Publish'
        inputs:
          contents: |
            MultiStagePipelineExample/**/*
          targetFolder: $(Build.ArtifactStagingDirectory)
          #cleanTargetFolder: false # Optional
          #overWrite: false # Optional
          #flattenFolders: false # Optional
          #preserveTimestamp: false # Optional

      - task: PublishBuildArtifacts@1
        inputs:
          PathtoPublish: $(Build.ArtifactStagingDirectory)
          ArtifactName: '${{ set.resource }}${{ parameters.moduleName}}-${{ set.environment }}'
          publishLocation: 'Container'
        enabled: true
```

&nbsp; 

## Release Template

The called release file is then read by the build agent:

```yaml
parameters:
  stage: []
  moduleName: $(moduleName)

jobs:
  - ${{ each set in parameters.Stage }}:  # This creates one job node for each node in the "stage" parameter.
    - job: 'Release_${{ set.environment }}'
      dependsOn:
        - Build_${{ set.environment }}
        - ${{ if in( set.prevenvironment, 'test', 'staging' ) }}:
          - Release_${{ set.prevenvironment }}
      pool: Default
      timeoutInMinutes: 30
      displayName: Release_${{ set.environment }}
      steps:
      - task: PowerShell@2
        displayName: 'Run Script'
        inputs:
          targetType: inline
          script: |
                  write-host "This is a script for ${{ set.environment }}"
          arguments: >
            -Environment "${{ set.environment }}"
        enabled: true
```

&nbsp;  

# Appendix

&nbsp;  

## Troubleshooting

- To troubleshoot template expression variable replacements, export your pipeline run's logs and then open the initializeLog.txt file.  It will show you how it evaluates your template and what the result it.