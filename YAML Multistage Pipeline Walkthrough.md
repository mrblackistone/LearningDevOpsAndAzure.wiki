<!-- TOC -->

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
  - [Create a file](#create-a-file)
  - [Troubleshooting](#troubleshooting)
- [Variables property](#variables-property)
- [Stages property](#stages-property)
  - [Set up the pipeline in your Azure DevOps project](#set-up-the-pipeline-in-your-azure-devops-project)
- [Name property](#name-property)
- [Triggers property](#triggers-property)
- [Parameters property](#parameters-property)
- [Conditional Logic](#conditional-logic)
  - [Set up conditional logic](#set-up-conditional-logic)
- [Linking Templates](#linking-templates)
  - [Linked variables](#linked-variables)
  - [Linked stages](#linked-stages)
  - [Linked stage-specific variables](#linked-stage-specific-variables)
  - [Linked Build and Release](#linked-build-and-release)
- [Wrap-up](#wrap-up)

<!-- /TOC -->

# Introduction

The purpose of this document is to walk you through the creation, testing, and optimization of a YAML multistage pipeline.

A YAML pipeline is defined using one or more YAML template files and may have all, some, or none of the following properties, (other than "stages", which is mandatory):
- parameters
- variables
- name
- trigger
- pr
- schedules
- pool
- stages
- resources
- lockBehavior

Each has a specific purpose:

- The `parameters` and `variables` properties are used to supply or hold values that are referenced within the pipeline.
- The `name` property allows you to configure custom naming for each run of a pipeline.
- The `trigger`, `pr`, and `schedules` properties are used to control when a pipeline runs.
- The `pool` property identifies what build agent(s) the pipeline should use.
- The `stages` property contains the jobs and steps that a pipeline is to carry out.
- The `resources` property can contain a variety of resources, such as repositories or other pipelines, that this pipeline relies on.
- The `ockBehavior` property can be used to change the deployment behavior.

In this walk-through we are primarily concerned with the `parameters`, `variables`, `name`, `trigger`, and `stages` properties of the pipeline.

&nbsp;  

# Prerequisites

You will need the following:

- Visual Studio Code installed on your computer.
- Access to an Azure DevOps project where you can manage a repository, environments, pool authorization, and pipelines.
- A repository created in your project with a "dev" branch and a "main" branch.
- A clone of the repository to your local system.
- VS Code opened and using the "dev" branch of the cloned repository.

&nbsp;  

## Create a file

1. Open VS Code
2. Confirm the repository is set to the **dev** branch, and change it if it is not.
3. Create a new folder in the root of the repo called "Walkthrough".
4. Create a new YAML file named `MyApp.core.pipeline.yaml` in the "Walkthrough" folder and save it.

>Note that the filename contains the word "core".  What we're doing here is setting ourselves up to modularize the application deployment later on.  Instead of a single monolithic template that deploys an application's static components (such as networking), core components (such as the app service), optional components (such as an ETL logging solution), and application code itself, we instead break these out into smaller, modular components that can be updated individually without risk of accidentally changing something for another component.  *Most* shared values between these components can be referenced in a shared variables file, as we'll see later.

>This promotes code re-use in that optional modular components do not need to be removed from a template.  For example, if another app team wants to re-use this code but does not have rights to deploy networking in Azure, they simply don't use the networking template.  Or if they don't intend to implement the ETL logging solution, they can easily just leave that out as well.

&nbsp;  

## Troubleshooting

As you progress through this walk-through, please note the following:

- You may need to grant permissions for the pipeline to deploy to each environment.
- You may need to grant permissions for the pipeline to deploy to a pool.
- YAML is case-sensitive.  Note that "Pascal Case" (AnExample) is used for parameters and "Camel Case" (anExample) is used for variables, to illustrate case sensitivity and help differentiate between them.

&nbsp;  

# Variables property

Note:
- The `variables` pipeline property is optional.
- The `variables` property of a pipeline, stage, or job should appear before other properties **if** you want to reference its values using template expressions `${{ ref }}` further down in the file.

>Variables' values are not available to template expressions that appear earlier (higher up) in the file within a given scope.

>Macro syntax `$()` can be used to reference variables, at which point it won't matter whether the variables property is placed higher or lower within a given context (pipeline, stage, or job).  However, since these are resolved at runtime, their use can be problematic when combined with parameters and linked templates, as we'll see later.

Looking ahead, we know that we are going to have some values that we'll likely use repeatedly.  Before we get to that point, let's configure those values as variables so they only need to be defined or changed once.  This prevents issues where not all copies of a value are updated.

1. With VS Code open to the `MyApp.core.pipeline.yaml` file, add the following code to it:

```yaml
variables:
  - name: componentName
    value: core
  - name: componentVersion
    value: 1.0
```

The intent of this first pipeline is to deploy only the core infrastructure components of our application.  We're configuring this information here both to make this template re-usable with other component sets, and to give ourselves a single location to update these values rather than trying to track down multiple locations across one or more templates.

>Some repetition of values is unavoidable, such as within filenames.  Our intent here is to minimize it.

You now have a pipeline file that declares values for some variable names that we'll be referencing&mdash;but this is not enough to have a pipeline that will run.  For that we'll need a job...

&nbsp;  

# Stages property

Let's go ahead create the only mandatory part of a pipeline:  a stage containing a job.

>Explicitly declaring a stage is only necessary if you will have more than one stage.

>Explicitly declaring a job is only necessary if you explicitly declared a stage, or if you will have more than one job.

1. In VS Code, ensure you still have the `MyApp.core.pipeline.yaml` file open, and add the following code to it *below* the `variables` block:

```yaml
stages:
  - stage: stage1
    jobs:
      - job: job1
```

Your template should now look like this:
```yaml
variables:
  - name: componentName
    value: core
  - name: componentVersion
    value: 1.0

stages:
  - stage: stage1
    jobs:
      - job: job1
```

2. Save, stage, commit, and push this file to your repository.  You now have a minimal YAML pipeline that will run.

&nbsp;  

## Set up the pipeline in your Azure DevOps project

Now that we have defined a valid pipeline definition and pushed it to our repository, we can now configure a pipeline that uses the file as its definition.

1. Open a browser and navigate to your **Azure DevOps project**.
2. On the left side navigate to **Pipelines > Pipelines** and then click the **New pipeline** button.
3. If prompted for where you code resides, select **Azure Repos Git**.
4. If prompted to select a repository, select the **repository** containing your `MyApp.core.pipeline.yaml` file.
5. If prompted to configure your pipeline, select **Existing Azure Pipelines YAML file**.
6. Set the branch to **dev**.
7. Type the path to the file relative to the root of your repository.  (e.g. If your file exists in a folder called "Walkthrough" which is in the root of your repo, then your path would be Walkthrough/MyApp.core.pipeline.yaml)
8. You should now see the contents of your file displayed.  Click the **run** button.
9. Confirm that your pipeline runs successfully.
10. Navigate back to **Pipelines > Pipelines**, then click the **All** tab.
11. The most recent run should be yours, and will likely be named the same as your repository with a number in parenthesis (e.g. *MyRepoName (1)* ).
12. **Hover over** this run and click the **vertical ellipses** (three vertical dots) that appears, then select **Rename/move**.
13. Name the pipeline something more descriptive (such as "YAML Pipeline Walk-through") then click the **Save** button.

&nbsp;  

# Name property

You may notice that the run was assigned a default identifier `yyyyMMdd.r` which could be described as "the date plus an incrementing revision number".  This is the run's "name" or more formally its "build number".  With multiple pipelines running multiple times, relying on this default value can make it harder to find a specific run for the individual pipeline that you're concerned with.

1. To resolve this, we declare a custom name (build number) in our template.  In VS Code, ensure you still have the `MyApp.core.pipeline.yaml` file open, and add the following code to the bottom:

```yaml
name: MyApp-1.0-core-1.0-$(Build.SourceBranchName)-$(Date:yyyyMMdd)$(Rev:.r)
```

This will result in a run name that still uses a date and revision number, but preceded by the application's name, the app's version, the modular component name, the modular component version, and the source branch.

2. Save, stage, commit, and push this change to your repository.
3. Go to Azure DevOps to confirm that it runs successfully.
4. Finally, update the name property of the pipeline to the following:

```yaml
name: MyApp-1.0-$(componentName)-$(componentVersion)-$(Build.SourceBranchName)-$(Date:yyyyMMdd)$(Rev:.r)
```

We do this because this file is meant to be the primary (pipeline) template for the core infrastructure components of our application "MyApp".  At this point we will only need to make updates to the component name and version in the `variables` property of the pipeline.

Furthermore, if we want to re-use this template for another component of the application, we only need to copy the file with another name (e.g. MyApp.networking.pipeline.yaml) and change the value of the ComponentName variable (e.g. to "networking") and its version.

Your entire file should now look like this (comment optional):
```yaml
# Filename: MyApp.core.pipeline.yaml

variables:
  - name: componentName
    value: core
  - name: componentVersion
    value: 1.0

stages:
  - stage: stage1
    jobs:
      - job: job1

name: MyApp-1.0-$(componentName)-$(componentVersion)-$(Build.SourceBranchName)-$(Date:yyyyMMdd)$(Rev:.r)
```

5. Save, stage, commit, and push this change to your repository.
6. Go to Azure DevOps to confirm that it runs successfully.

&nbsp;  

# Triggers property

You may have noticed that your pipeline runs every time a push is made to the repository.  This is the default behavior, and the pipeline will run any time a push is made to *any* branch containing the file no matter what files are updated&mdash;even if the updated files are unrelated to the pipeline.

If we wanted to change our pipeline so it only runs manually, we could (**but won't**) add the following to the file:

```yaml
trigger: none
```

However, we do want to use **continuous integration** or "CI" to automatically run our pipeline each time an update is made.  But we don't want it to occur for *any* branch, so we'll define the branches we want...

1. In VS Code edit your `MyApp.core.pipeline.yaml` file by adding the following continuous integration (CI) trigger to the bottom of the file:

```yaml
trigger:
  - dev
  - main
```

This informs Azure DevOps that it should automatically run the pipeline if the incoming change was made to either of these two branches, but not to any others.  This syntax is simple and works well if we have dedicated branches containing only code that's relevant to our pipeline.  But for anything more complex, we should use a different syntax.

2. Our repository probably has other folders and files that have nothing to do with our app's core components, and it would be wasteful to run this pipeline every single time any unrelated file is changed, so go ahead and modify your newly-added trigger so it looks like the following:

```yaml
trigger:
  batch: true
  branches:
    include:
      - dev
      - main
  paths:
    include:
      - Walkthrough
```

This does several things.
- The `batch: true` tells Azure DevOps to only run the pipeline once if several commits are all received in a short period of time.
- The `include` filter on `branches` does the same thing that the simpler version of the trigger did.
- The `include` filter on `paths` now allows us to restrict which specific files will trigger a run when changed.  In this case a change to *any* file in the "Walkthrough" folder in the root of the repository.

Your entire file should now look like this:
```yaml
# Filename: MyApp.core.pipeline.yaml

variables:
  - name: componentName
    value: core
  - name: componentVersion
    value: 1.0

stages:
  - stage: stage1
    jobs:
      - job: job1

name: MyApp-1.0-$(componentName)-$(componentVersion)-$(Build.SourceBranchName)-$(Date:yyyyMMdd)$(Rev:.r)

trigger:
  batch: true
  branches:
    include:
      - dev
      - main
  paths:
    include:
      - Walkthrough
```

3. Save, stage, commit, and push this change to your repository.
4. Go to Azure DevOps to confirm that it completes successfully.

&nbsp;  

# Parameters property

Parameters allow us to feed values into a template:
- During a manual execution of the pipeline by someone using the Azure DevOps GUI.
- By one template to another template that it calls (see "linking templates" later in this guide).

Parameters can also be used to declare lists that we can iterate through to carry out identical tasks multiple times using their `default` value property.

1. Modify your `MyApp.core.pipeline.yaml` file to add the following **to the top** of the file:

```yaml
parameters:
  - name: ProdStages
    type: object
    default:
      - test
      - staging
      - prod
  - name: DevStages
    type: object
    default:
      - dev
```

The intent of these two parameters is to provide lists of deployment stages we will iterate through.  We use two different lists because we're going to iterate through one when updates are made to the "dev" branch, and the other when pull requests to the "main" branch are completed.

>The purpose behind this is we want rapid and repeated deployments to "dev" resources based on updates to the "dev" branch, but without slowing the process with pull request approvals or risking unintended changes making their way to production.  When dev passes all of our tests, we would then go through a pull request to the "main" branch with code and test result reviews and team lead approval.  A successful pull request would then be subject to deployments, tests, and automated and manual approvals as the pipeline goes through the "test", "staging" and finally "prod" stages.

Your template should now look like this:

```yaml
# Filename: MyApp.core.pipeline.yaml

parameters:
  - name: ProdStages
    type: object
    default:
      - test
      - staging
      - prod
  - name: DevStages
    type: object
    default:
      - dev

variables:
  - name: componentName
    value: core
  - name: componentVersion
    value: 1.0

stages:
  - stage: stage1
    jobs:
      - job: job1

name: MyApp-1.0-$(componentName)-$(componentVersion)-$(Build.SourceBranchName)-$(Date:yyyyMMdd)$(Rev:.r)

trigger:
  batch: true
  branches:
    include:
      - dev
      - main
  paths:
    include:
      - Walkthrough
```

2. Save, stage, commit, and push this change to your repository.
3. Go to Azure DevOps to confirm that it completes successfully.

&nbsp;  

# Conditional Logic

Now we'll do something that's quite a bit more complex.  We're going to implement conditional logic to determine which collection of stages to deploy, iterating through the appropriate list.

- If the source branch for a change is "dev" we're going to want a build and a release to run for just the stages associated with that branch (e.g. "dev" only).
- If the source branch for a change is "main" we're going to want a build and a release to run for just the stages associated with that other branch (e.g. "test", "staging", and "prod" stages *in that order*).
- If the source branch for a change is anything other than "dev" or "main", we don't want any builds or releases to run.

&nbsp;  

## Set up conditional logic

1. First, in VS Code open your `MyApp.core.pipeline.yaml` file and replace the entire `stages` block with the following:

```yaml
stages:
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/dev') }}:
    - stage: stage1
      jobs:
        - job: job1
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/main') }}:
    - stage: stage1
      jobs:
        - job: job1
```

These conditional expressions cause Azure DevOps at compile time to check the source branch of the pipeline.
- If the source branch is "dev" the first `if` expression will evaluate `true` and be replaced with its contents.
- The same is true for the second expression if the source branch is "main".
- Since there can only be one source branch for any run, only one of these evaluates as `true`.
- Since no other branches are defined, any other source branch will result in an empty `stages` property *and an error*.

Right now the contents of both are the same, a single stage with a single job and no steps, so it doesn't matter which branch triggers the pipeline.

>The trigger and the conditional logic match, so `stages` will always be populated with a stage that has a job during an following an automatic CI trigger.  However, if another branch is added to the trigger, or if someone manually runs the pipeline using a different branch, you'll wind up with an empty `stages` property which will throw an error.

At this point we have two identical placeholder blocks of code&mdash;one to run when the source branch is "dev" and one for when it's "main".  Now that we have the branch-specific logic in place; it's time to include automatic iteration through lists of deployment stages, depending on the source branch.

2. Modify your `MyApp.core.pipeline.yaml` file and update the `stages` block to look like the following:

```yaml
stages:
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/dev') }}:
    - ${{ each stageName in parameters.DevStages }}:
      - stage: stage1
        jobs:
          - job: job1
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/main') }}:
    - ${{ each stageName in parameters.ProdStages }}:
      - stage: stage1
        jobs:
          - job: job1
```

3. Save, stage, commit, and push this change to your repository.
4. Then go to Azure DevOps to run it and confirm that it completes successfully.

After pushing to "dev" your run should complete successfully.  But if you try a pull request to merge this file into the "main" branch you'll get an error that you can only have one stage of any given name in a pipeline's run.  That's because we hard-coded the stage's name as "stage1" in the block that depends on "main" and iterates through the three values in the "prodStages" parameter.

Since we're re-using a block of code while iterating through a list, we need to ensure unique elements (such as the stage's name) are unique for each iteration within the parent `stages` property.

5. Modify your `MyApp.core.pipeline.yaml` file and update the `stages` block to look like the following:

```yaml
stages:
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/dev') }}:
    - ${{ each stageName in parameters.DevStages }}:
      - stage: stage-${{ stageName }}
        jobs:
          - job: job1
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/main') }}:
    - ${{ each stageName in parameters.ProdStages }}:
      - stage: stage-${{ stageName }}
        jobs:
          - job: job1
```

Now each iteration will append the value of "stageName", which is obtained from the list we're iterating through.  Since each value is unique, each stage will have a unique name.

6. Save, stage, commit, and push this change to your repository.
7. Then go to Azure DevOps to run it and confirm that it completes successfully.

&nbsp;  

# Linking Templates

We currently have a running pipeline that's defined entirely in a single file.  If we stay with this, we could defined two (or more) identical blocks of code in our template that contain the actual steps to be carried out, one for an update to the "dev" branch, and another for updates to the "main" branch.  But our end goal is to avoid duplicating code unnecessarily and to leverage modular and re-usable templates.

&nbsp;  

## Linked variables

Let's start with something simple by moving values that will be shared across all component-level pipelines for a single application to their own file.  In our example this will include the application name and application version.

To do this, we will need to modify two files:

- Update the "core" pipeline file to:
   - Reference a shared file that will contain the application's shared variables.
   - Reference these new variables.
- Create the shared variables file and populate it with any shared values.

1. First, modify your `MyApp.core.pipeline.yaml` file's `variables` section to look like this:

```yaml
variables:
  - name: componentName
    value: core
  - name: componentVersion
    value: 1.0
  - template: MyApp.variables.yaml
```

This allows you to define additional variables for the pipeline in a separate file.

2. Next, modify your `MyApp.core.pipeline.yaml` file's `name` property to look like this:

```yaml
name: $(applicationName)-$(applicationVersion)-$(componentName)-$(componentVersion)-$(Build.SourceBranchName)-$(Date:yyyyMMdd)$(Rev:.r)
```

This removes the hard-coded values for application name and version from the pipeline's `name` property and replaces them with variable references.

Your pipeline file should now look like this:

```yaml
# Filename: MyApp.core.pipeline.yaml

parameters:
  - name: ProdStages
    type: object
    default:
      - test
      - staging
      - prod
  - name: DevStages
    type: object
    default:
      - dev

variables:
  - name: componentName
    value: core
  - name: componentVersion
    value: 1.0
  - template: MyApp.variables.yaml

stages:
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/dev') }}:
    - ${{ each stageName in parameters.DevStages }}:
      - stage: stage-${{ stageName }}
        jobs:
          - job: job1
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/main') }}:
    - ${{ each stageName in parameters.ProdStages }}:
      - stage: stage-${{ stageName }}
        jobs:
          - job: job1

name: $(applicationName)-$(applicationVersion)-$(componentName)-$(componentVersion)-$(Build.SourceBranchName)-$(Date:yyyyMMdd)$(Rev:.r)

trigger:
  batch: true
  branches:
    include:
      - dev
      - main
  paths:
    include:
      - Walkthrough
```

3. Next, create a new file in the **Walkthrough** folder of your repository and name it **MyApp.variables.yaml**.

>Notice that we've dropped the component name "core" from the new file's filename.  This is because the purpose of the file is to hold values that are shared amongst all of an application's components.

4. In VS Code, modify **MyApp.variables.yaml** and add the following code to it:

```yaml
# MyApp.variables.yaml

variables:
  - name: applicationName
    value: MyApp
  - name: applicationVersion
    value: 1.0
```

5. Save both files.
6. Stage, commit, and push their changes to your repository.
7. Go to Azure DevOps and confirm that the run completes successfully.

&nbsp;  

## Linked stages

To eliminate the duplicate code block from `stages` we're going to move that code into an external template, and then reference that template in the `stages` property of the pipeline's template.

1. First, modify your `stages` property to look like the following:

```yaml
stages:
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/dev') }}:
    - ${{ each stageName in parameters.DevStages }}:
      - template: ${{ variables.applicationName }}.${{ variables.componentName }}.stages.yaml
        parameters:
          Stage: ${{ stageName }}
          ApplicationName: ${{ variables.applicationName }}
          ComponentName: ${{ variables.componentName }}
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/main') }}:
    - ${{ each stageName in parameters.ProdStages }}:
      - template: ${{ variables.applicationName }}.${{ variables.componentName }}.stages.yaml
        parameters:
          Stage: ${{ stageName }}
          ApplicationName: ${{ variables.applicationName }}
          ComponentName: ${{ variables.componentName }}
```

This block of code replaces the duplicated `stage` and `job` with a template reference to an external file, and supplies values that the other template will need.

>The file names are constructed based on variables.  This avoids having these values stored in multiple locations and makes these templates far easier to re-use for different apps or different sub-components of an app.

Obviously we cannot avoid duplication of values in all locations.  Filenames, for example, cannot contain references to variables' values.  But we're minimizing the number of locations these values are stored.

2. Since our pipeline will call an external template for the stages once for each input value, please proceed with creating a new file in the **Walkthrough** folder of your repository and name it **MyApp.core.stages.yaml**.
3. Add the following code to it:

```yaml
# MyApp.core.stages.yaml

parameters:
  - name: Stage
    type: string
  - name: ApplicationName
    type: string
  - name: ComponentName
    type: string

stages:
- stage: ${{ parameters.Stage }}
  variables:
    - template: ${{ parameters.ApplicationName }}.${{ parameters.ComponentName }}.stagevariables.yaml
      parameters:
        stage: ${{ parameters.Stage }}
  jobs:
    - template: ${{ parameters.ApplicationName }}.${{ parameters.ComponentName }}.build.yaml
      parameters: 
        Stage: ${{ parameters.Stage }}
    - template: ${{ parameters.ApplicationName }}.${{ parameters.ComponentName }}.release.yaml
      parameters:
        ApplicationName: ${{ parameters.ApplicationName }}
        ArtifactName: MSPYAML_${{ parameters.Stage }}
        Stage: ${{ parameters.Stage }}
        StaticResourceGroup: $(staticRG)
        DynamicResourceGroup: $(dynamicRG)
        DeployFirewall:  $(deployFirewall)
        AnArray: $(anArray)
        AnObject: $(anObject)
```

We now have a single definition of our stage that can be called repeatedly.

Our **stages** template references three other templates that we haven't created yet:
- MyApp.core.stagevariables.yaml
- MyApp.core.build.yaml
- MyApp.core.release.yaml

4. Create each of the three files listed above in the **Walkthrough** folder of your repo.

&nbsp;  

## Linked stage-specific variables

1. In VS Code edit **MyApp.core.stagevariables.yaml** and add the following code to it:

```yaml
# MyApp.core.stagevariables.yaml

parameters:
  - name: Stage
    type: string
    default: dev
    values:
      - dev
      - test
      - staging
      - prod
    displayName: Deployment Stage

variables:
  ${{ if eq(parameters.Stage, 'dev')}}:
    system.debug: true
    staticRG: MyApp-sta-dev
    dynamicRG: MyApp-dyn-dev
    deployFirewall: false
    anArray: >
      [
        {
          "id": "/subscriptions/subscriptionID"
        },
        {
          "id": "/subscriptions/subscriptionID2"
        }
      ]
    anObject: >
      {
        "key1": "val1",
        "key2": "val2"
      }

  ${{ if eq(parameters.Stage, 'test')}}:
    system.debug: false
    staticRG: MyApp-sta-test
    dynamicRG: MyApp-dyn-test
    deployFirewall: true
    anArray: >
      [
        {
          "id": "/subscriptions/subscriptionID"
        },
        {
          "id": "/subscriptions/subscriptionID2"
        }
      ]
    anObject: >
      {
        "key1": "val1",
        "key2": "val2"
      }

  ${{ if eq(parameters.Stage, 'staging')}}:
    system.debug: false
    staticRG: MyApp-sta-staging
    dynamicRG: MyApp-dyn-staging
    deployFirewall: true
    anArray: >
      [
        {
          "id": "/subscriptions/subscriptionID"
        },
        {
          "id": "/subscriptions/subscriptionID2"
        }
      ]
    anObject: >
      {
        "key1": "val1",
        "key2": "val2"
      }

  ${{ if eq(parameters.Stage, 'prod')}}:
    system.debug: false
    staticRG: MyApp-sta-prod
    dynamicRG: MyApp-dyn-prod
    deployFirewall: true
    anArray: >
      [
        {
          "id": "/subscriptions/subscriptionID"
        },
        {
          "id": "/subscriptions/subscriptionID2"
        }
      ]
    anObject: >
      {
        "key1": "val1",
        "key2": "val2"
      }
```

This **stagevariables** file contains stage-specific values.  The **stage** template passes the stage name to this template, which in turn determines which set of values are assigned to certain variables.  The **stage** template then uses those variables when passing values to the release.

>For instance, you may not want to wait through a lengthy deployment of an expensive Azure Firewall during your dev stage, but find it necessary to protection the production application deployed by the prod stage.  So you'd set that variable to `false` for the dev stage and `true` for the prod stage.

In **stagevariables** we also demonstrate the use of folding scalars in the values for "anObject" and "anArray" to demonstrate how you can input formatted JSON as strings, to be consumed by ARM templates that expect objects and arrays to be provided as strings.

&nbsp;  

## Linked Build and Release

Since the **stages** template also references a template for the build and another template for the release, we'll need to update those files as well.

1. Add the following code to the newly created **MyApp.core.build.yaml** template:

```yaml
# MyApp.core.build.yaml

parameters:
  - name: Stage
    type: string
    displayName: Build Stage
    default: dev
    values:
      - dev
      - test
      - staging
      - prod

jobs:
- job: Build_${{ parameters.Stage }}
  steps:
    # ----------------------------------------------------------------
    # If using Azure DevOps Services Online:
    - task: PublishPipelineArtifact@1
      inputs:
        targetPath: $(System.DefaultWorkingDirectory)/MyCode/2.Examples/MultiStagePipelineYAML/Version3
        artifactName: MSPYAML_${{ parameters.Stage }}
        artifactType: pipeline
    # ----------------------------------------------------------------

    # ----------------------------------------------------------------
    # If using Azure DevOps Server:
    #- task: PublishBuildArtifacts@1
    #  inputs:
    #    PathtoPublish: $(System.DefaultWorkingDirectory)/MyCode/2.Examples/MultiStagePipelineYAML/Version3
    #    ArtifactName: MSPYAML_${{ parameters.Stage }}
    #    publishLocation: Container
    # ----------------------------------------------------------------
```

2. If you're pushing updates to an Azure DevOps Server, uncomment that task and comment out (or remove) the Azure DevOps Services version of the task.

You now have a build definition that simply takes the contents of your Walkthrough folder and publishes them.

3. Add the following code to the newly created **MyApp.core.release.yaml** template:

```yaml
# MyApp.core.release.yaml

parameters:
  - name: Stage
    type: string
    displayName: Release Stage
    default: dev
    values:
      - dev
      - test
      - staging
      - prod
  - name: ApplicationName
    type: string
  - name: ArtifactName
    type: string
  - name: StaticResourceGroup
    type: string
  - name: DynamicResourceGroup
    type: string
  - name: DeployFirewall
    type: string
  - name: AnArray
    type: string
  - name: AnObject
    type: string

jobs:
- deployment: Release_${{ parameters.Stage }}
  dependsOn:
    - Build_${{ parameters.Stage }}
  environment: ${{ parameters.ApplicationName }}-${{ parameters.Stage }}
  timeoutInMinutes: 5
  displayName: Release_${{ parameters.Stage }}
  strategy:
    runOnce:
      deploy:
        steps:
          # -------------------------------------------------------------------------
          # If using Azure DevOps Services Online:
          - task: DownloadPipelineArtifact@2
            displayName: Download Build Artifact
            inputs:
              buildType: current
              artifactName: ${{ parameters.ArtifactName }}
              targetPath: $(System.ArtifactsDirectory)/${{ parameters.ArtifactName }}
          # -------------------------------------------------------------------------

          # -------------------------------------------------------------------------
          # If using Azure DevOps Server:
          #- task: DownloadBuildArtifacts@1
          #  inputs:
          #    artifactName: ${{ parameters.ArtifactName }}
          #    downloadPath: $(System.ArtifactsDirectory)
          # -------------------------------------------------------------------------

          - task: PowerShell@2
            # The following task properties are common to all task types:
            enabled: true                        # Set to false to disable the task.
            condition: succeeded()               # Expression to determine if this task should run.
            continueOnError: true                # Continue running even on failure?.  (false,n,no,off,on,true,y,yes)
            displayName: 'List Folder Contents After Download'  # Display name of the step.
            name: 'Run_Script_After'             # ID of the step.
            target: host                         # Container (resources:containers:container) in which to run this task.  'Host' is default.
            env:                                 # Variables to map into the process' environment.
              thisIsAKey: 'This is a value'
              thisIsAnotherKey: 'Another value'
            timeoutInMinutes: 15                 # Time to wait for this task to complete before the server kills it.
            retryCountOnTaskFailure: 1           # Number of retries if the task fails.
            # The following task properties are specific to this (PowerShell@2) task type.
            inputs:
              targetType: inline
              script: |
                write-host "`n`nThis is a script for stage ${{ parameters.Stage }}"
                Write-Host "`n`nContents of Staging Directory:`n`n"
                get-childitem -Path "$(Build.StagingDirectory)"
                Write-Host "`n`nContents of Binaries Directory:`n`n"
                get-childitem -Path "$(Build.BinariesDirectory)"
                Write-Host "`n`nContents of Sources Directory:`n`n"
                get-childitem -Path "$(Build.SourcesDirectory)"
                Write-Host "`n`nParameter 'StaticResourceGroup' is set to ${{ parameters.StaticResourceGroup }}`n`n"
                Write-Host "`n`nParameter 'DynamicResourceGroup' is set to ${{ parameters.DynamicResourceGroup }}`n`n"
                Write-Host "`n`nParameter 'DeployFirewall' is set to ${{ parameters.DeployFirewall }}`n`n"
                Write-Host "`n`nParameter 'AnArray' is set to ${{ parameters.AnArray }}`n`n"
                Write-Host "`n`nParameter 'AnObject' is set to ${{ parameters.AnObject }}`n`n"
```
4. If you're pushing updates to an Azure DevOps Server, uncomment that task and comment out (or remove) the Azure DevOps Services version of the task.

You now have a release that consumes the artifact created by the previous build.  Note the use of a `dependsOn` property to ensure the release job does not run at the same time as the build job.

5. Confirm that you now have the following files:
   - MyApp.core.pipeline.yaml
   - MyApp.variables.yaml
   - MyApp.core.stages.yaml
   - MyApp.core.stagevariables.yaml
   - MyApp.core.build.yaml
   - MyApp.core.release.yaml

6. Save, stage, commit, and push all of these changed files to your repository.
7. Go to Azure DevOps to confirm that it runs successfully.

To summarize, the purpose of each is as follows:
- MyApp.core.pipeline.yaml
   - Entry point to the pipeline for deploying **core** infrastructure components for the application.
   - Holds variables with values that only apply to the core components of the application.
- MyApp.variables.yaml
   - Holds values for variables common to all components (core, networking, code, ETL, etc.) of the application.
- MyApp.core.stages.yaml
   - Eliminates duplication of the stage logic, allowing multiple runs of the same template based on input values.
- MyApp.core.stagevariables.yaml
   - Uses conditional logic based on the value of the `Stage` parameter to determine what values to assign to given variables for use in the build and/or release.
- MyApp.core.build.yaml
   - Contains the build steps, used to generate artifacts that will be used by the release.
- MyApp.core.release.yaml
   - Contains the release steps, which normally would deploy an application (but in this walk-through's example simply runs an inline script to confirm that values have been properly passed).

&nbsp;  

# Wrap-up

You now have the basic framework for a pipeline that deploys only the dev stage when commits are made to its folder in the dev branch, and deploys the test, staging, and prod stages when a pull request to main contains changes to the app's files.  You've also seen how environments can be associated with deployment stages to track successful runs at each stage.  You can configure the production environment to require manual approval before its build and release will run. 