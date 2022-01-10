# Introduction

In this document we step-by-step construct a complex Kusto query from a basic one.

Since each reader will have access to different tables depending on their environment, we will define custom tables to work with.  One will be a table named "UserAttempt" that contains information about the status of things users attempted to do and where they were logged in from.  The other will be named "EventAction" detailing actions attempted against resources.

# Example 1 - Using Correlation IDs

## Initialize Custom Tables

```
let UserAttempt = datatable(TimeGenerated:datetime, UPN:string, CorrelationID:int, Status:string, InternalIP:bool)[
    "2022-01-05 20:00:05Z","maurice@contoso.com",782,"Pending",true,
    "2022-01-15 12:13:05Z","samantha@contoso.com",561,"Pending",false,
    "2022-01-05 16:00:05Z","eli@fabrikam.com",212,"Failed",false,
    "2022-01-05 20:02:05Z","leigh@fabrikam.com",887,"Succeeded",true,
    "2022-01-05 20:01:05Z","maurice@fabrikam.com",344,"Pending",true
];
let EventAction = datatable(TimeGenerated:datetime, ResourceID:int, CorrelationID:int, Action:string, Properties:dynamic)[
    "2022-01-05 20:00:06Z",5,782,"Delete",dynamic({'StatusReason':'Processing'}),
    "2022-01-05 12:13:07Z",17,561,"Modify",dynamic({'StatusReason':'Processing'}),
    "2022-01-05 16:00:08Z",23,212,"Read",dynamic({'StatusReason':'Insufficient Permissions'})
];

```

Going forward, we'll assume these custom tables appear at the very top of the query, above what we specify below.  There can be no blank lines at any point in the entire query.

## Basic query

To obtain the information in the UserAttempt table:

`UserAttempt`

## Filter By Time

Lot Analytics is optimized to filter on datetime values, so we make that our first filter to reduce the amount of data we have to process.

`UserAttempt | where TimeGenerated >= datetime("2022-01-01 00:00:00z")`

## Use Correlation IDs to Join Tables

We join the EventAction table to the UserAttempt table using their CorrelationID values.  We use a leftouter join to ensure we include **all** users' status, even if there's no correlated event available in the EventAction table.

```
UserAttempt
| where TimeGenerated >= datetime("2022-01-01 00:00:00z")
| join kind=leftouter EventAction on CorrelationID
```

## Eliminate Unneeded Columns and Rename Others

```
UserAttempt
| where TimeGenerated >= datetime("2022-01-01 00:00:00z")
| join kind=leftouter EventAction on CorrelationID
| project Time = TimeGenerated, UPN, Status, InternalIP, ResourceID, Action, Properties
```

## Unpack a Nested Value

```
UserAttempt
| where TimeGenerated >= datetime("2022-01-01 00:00:00z")
| join kind=leftouter EventAction on CorrelationID
| project Time = TimeGenerated, UPN, Status, InternalIP, ResourceID, Action, Properties
| extend Reason = tostring(Properties.StatusReason)
```

## Drop Unnecessary Property Bag

```
UserAttempt
| where TimeGenerated >= datetime("2022-01-01 00:00:00z")
| join kind=leftouter EventAction on CorrelationID
| project Time = TimeGenerated, UPN, Status, InternalIP, ResourceID, Action, Properties
| extend Reason = tostring(Properties.StatusReason)
| project-away Properties
```

## Create a Domain Property

```
UserAttempt
| where TimeGenerated >= datetime("2022-01-01 00:00:00z")
| join kind=leftouter EventAction on CorrelationID
| project Time = TimeGenerated, UPN, Status, InternalIP, ResourceID, Action, Properties
| extend Reason = tostring(Properties.StatusReason)
| project-away Properties
| extend Domain = extract('([a-z0-9-]+.[a-z0-9]{2,3})$', 1, UPN)
```

## Visualize

Our data is now formatted in a way that we want it for a variety of visualizations.  First we defined our data, then combined it with other relevant data, filtered out what we don't need to speed processing and reduce costs, and then manipulated the dataset to get it to where it's useful for constructing meaningful reports and visualizations.

Here we show several different things you can do with this data.  Simply choose any of the following and add it to the end of the existing query.

### Count the number of records

`| count`

### Get number of unique users by whether they are coming from internal IP addresses

```
| distinct UPN, InternalIP
| summarize count(UPN) by InternalIP
```

### See number of domains seen per day

```
| project Domain, Day = bin(Time, 1d)
| distinct Domain, Day
| summarize count(Domain) by Day
```

### Same, but as a chart

```
| project Domain, Day = bin(Time, 1d)
| distinct Domain, Day
| summarize count(Domain) by Day
| render columnchart 
```