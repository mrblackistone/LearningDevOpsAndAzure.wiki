# Table of Contents
<!-- TOC -->

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
    - [Additional Information](#additional-information)
    - [KQL Best Practices](#kql-best-practices)
        - [Do](#do)
        - [Don't](#dont)
    - [Table Name Quick Reference](#table-name-quick-reference)
    - [Command Summary](#command-summary)
- [Tabular Expression Statements](#tabular-expression-statements)
    - [TableName – Retrieves the contents of a specific table from within the current workspace](#tablename--retrieves-the-contents-of-a-specific-table-from-within-the-current-workspace)
    - [search - Finds values across one or more tables.](#search---finds-values-across-one-or-more-tables)
    - [workspace'WorkspaceName'.TableName - Retrieves the contents of a table from another workspace](#workspaceworkspacenametablename---retrieves-the-contents-of-a-table-from-another-workspace)
- [Common Table Formatting Operators](#common-table-formatting-operators)
    - [where - Filters rows records based on the values found in each row's columns](#where---filters-rows-records-based-on-the-values-found-in-each-rows-columns)
        - [Example 1](#example-1)
        - [Example 2](#example-2)
    - [project and project-away - Filters columns by column name](#project-and-project-away---filters-columns-by-column-name)
        - [Example 1](#example-1)
        - [Example 2](#example-2)
    - [distinct - Generates a list of de-duplicated de-duped values](#distinct---generates-a-list-of-de-duplicated-de-duped-values)
        - [Example](#example)
    - [top - Returns the top rows based on the values found within a column](#top---returns-the-top-rows-based-on-the-values-found-within-a-column)
        - [Example](#example)
    - [extend - Extends the output to include a new column property and assigns it a friendly name](#extend---extends-the-output-to-include-a-new-column-property-and-assigns-it-a-friendly-name)
        - [Example](#example)
    - [take - Limits the number of records returned, chosen <u>at random</u>](#take---limits-the-number-of-records-returned-chosen-uat-randomu)
        - [Example](#example)
    - [sort - Sorts the output](#sort---sorts-the-output)
        - [Example](#example)
    - [summarize - Summarizes the returned records](#summarize---summarizes-the-returned-records)
        - [Example 1](#example-1)
        - [Example 2](#example-2)
    - [render - Formats the output as a chart](#render---formats-the-output-as-a-chart)
        - [Example 1](#example-1)
    - [count - Returns a raw count of found records.](#count---returns-a-raw-count-of-found-records)
        - [Example](#example)
- [Scalar Operators](#scalar-operators)
    - [DateTime and TimeSpan Operators](#datetime-and-timespan-operators)
        - [now - Returns the current datetime](#now---returns-the-current-datetime)
        - [ago - Returns a datetime in the past or future relative to now](#ago---returns-a-datetime-in-the-past-or-future-relative-to-now)
        - [between - Specifies a range of datetimes](#between---specifies-a-range-of-datetimes)
        - [startof...](#startof)
        - [endof...](#endof)
        - [datetime, timespan, and numeric values](#datetime-timespan-and-numeric-values)
        - [format_datetime and format_timespan](#format_datetime-and-format_timespan)
            - [Example](#example)
        - [datetime_part](#datetime_part)
    - [String Operators](#string-operators)
        - [extract - Extract part of a string based on a regex match](#extract---extract-part-of-a-string-based-on-a-regex-match)
        - [parse - Parses a string into separate strings in new columns](#parse---parses-a-string-into-separate-strings-in-new-columns)
        - [todynamic / parse_json / toobject / tostring](#todynamic--parse_json--toobject--tostring)
        - [split](#split)
        - [Miscellaneous String Operators](#miscellaneous-string-operators)
        - [strcat](#strcat)
    - [Other](#other)
        - [sort - Sort by a column's values](#sort---sort-by-a-columns-values)
        - [iif](#iif)
        - [case](#case)
        - [isempty and isnull](#isempty-and-isnull)
        - [print](#print)
- [Advanced Expressions - Tabular and Setup](#advanced-expressions---tabular-and-setup)
    - [let](#let)
    - [datatable](#datatable)
    - [join](#join)
        - [Join Types](#join-types)
    - [union](#union)
    - [materialize](#materialize)
- [Advanced Expressions - Log Searches](#advanced-expressions---log-searches)
    - [any](#any)
    - [arg_max and arg_min](#arg_max-and-arg_min)
    - [countif](#countif)
    - [dcount](#dcount)
    - [dcountif](#dcountif)
    - [makeset and makelist](#makeset-and-makelist)
    - [mvexpand](#mvexpand)
    - [max and min](#max-and-min)
    - [percentiles](#percentiles)
    - [pivot](#pivot)
        - [Example 1](#example-1)
        - [Example 2](#example-2)
        - [Example 3](#example-3)
    - [prev and next](#prev-and-next)
    - [sum](#sum)
    - [sumif](#sumif)
    - [top-nested](#top-nested)
    - [parse_json and tostring](#parse_json-and-tostring)
- [Join versus Union](#join-versus-union)
    - [Join](#join)
    - [Union](#union)
    - [](#)
- [Appendix:  Data Types](#appendix--data-types)
- [Appendix:  Example Queries](#appendix--example-queries)
    - [Example Log Analytics Queries](#example-log-analytics-queries)
    - [Example Application Insights Queries](#example-application-insights-queries)
- [Appendix:  Cheat Sheet](#appendix--cheat-sheet)

<!-- /TOC -->

# Introduction

Most simple Kusto Query Language (KQL) queries in Log Analytics start either with a table name (e.g. `AzureActivity`), or with a command to search for specific items (e.g. `search in (AzureActivity) "failed"`); either way, this is a tabular expression statement (which is a statement that produces data arranged in a table composed of columns (attributes) and rows (records)).

This may then be followed by operators that restructure the data in the table, and are bound together with the pipe (|) delimiter.  These operators allow you to filter, combine, sort, summarize, calculate, or otherwise manipulate the data returned by the query.  (e.g. `AzureActivity | where TimeGenerated >= (1d)`)

More advanced queries may begin with one or more "let" statements to assign values, tables, queries, or functions to variable names (e.g. `let TimeFrame = ago(1d); AzureActivity | where TimeGenerated >= TimeFrame;`).  More information on these is found later in this document.

## Additional Information

Note:  Kusto (KQL) queries are case-sensitive by default.  References to tables will fail if capitalization does not match.

Note that comments are sometimes included in the following example queries.  Comments allow you to include a description of how a particular query functions within the query itself and are preceded by a double solidus (forward slash): `//`

Sometimes you'll see column names that end with an underscore and a single letter.  These indicate that the property is of a specific data type:
_s - String
_g - GUID stored as string
_b - Boolean
_d - Number (Double)
_t - DateTime

Sometimes you'll see column names that end with an underscore and a single letter.  These indicate that the property is of a specific data type:
_s - String
_g - GUID stored as string
_b - Boolean
_d - Number (Double)
_t - DateTime

## KQL Best Practices

The most appropriate order to construct a Kusto query is as follows:

- Prepare query
  - Use **let** to define re-usable values, functions, lookup tables, etc.
- Obtain data
  - Use **let** to define sub-queries to be used later, with their own filters
  - Use **materialize()** to obtain data that should not change in the seconds leading up to the run of another section of the query
  - Define which **table** you are pulling data from.
  - Use **join** or **union** to combine data from different tables.
- Filter data
  - **where** to restrict the time period of the data first.
  - **where** to further filer the data.
  - Use **project** and/or **project-away** to rename and filter columns.
- Prepare data
  - Use **tostring()** and **todynamic()** to obtain data from a nested dynamic object that's formatted as a string.
  - Use **extract()** to obtain data from within a specific string.
  - Use **extend** to create a new column using data from existing columns.
  - **evaluate pivot()** should be used if values in a column need to become their own columns.
  - **sort** allows you to put records in a specific order.
- Analyze data
  - Use **summarize** to create a summary from the prepared data.
- Display data
  - **top** to obtain records by top values in a sorted list.

### Do


- Use datetime filters first.  Log Analytics is optimized to filter by datetime values.
- Use other filters that remove the majority of the data second.
- Use filters as early as possible, especially before using the "extend" operator.
- Where appropriate, show preference for "has" operators over "contains" operators, as they are more performant.
  -  Example:  `Perf | where * hasprefix "Bytes"`)
- Look in specific columns rather than using wildcards (*).
  - Example: `Perf | where CounterName hasprefix "Bytes"`
- When using join, make the table with fewer rows come first (the left table).
  - So if Table1 has 1,000 records over the past hour, and Table2 has 8,000 records over the same timeframe, then Table1 should be the first (left) table
- When using join, first project only the needed columns from both sides.
- When extracting fields from dynamic objects across millions of rows, use materialize to reduce the impact of column extraction.

### Don't

- Do not run queries for the first time without limiting the results using a limit or count at the end.
- If you are applying conversions (todynamic(), tostring(), etc.) to billions of records, reshape your query to reduce the data fed into the conversion.
- Don't use `tolower(ColumnName) == "lowercasestring"` to do case insensitive comparisons.  Instead use `ColumnName =~ "lowercasestring"`
- Don't filter on a calculated column, if you can filter on a table column

## Table Name Quick Reference

|Type of Data|Log Name|
|-----|-----|
|Azure Activity Logs|`AzureActivity`|
|Azure AD Sign-in Logs|`AADSignInLogs_CL`|
|Azure Firewall Traffic Logs|`AzureFirewallApplicationRule` and `AzureFirewallNetworkRule`|
|Azure NSG Flow Logs|`AzureNetworkAnalytics_CL`|
|VM Performance Counters|`Perf`|
|VM Client Health|`Heartbeat`|
|VM Windows Security Logs|`SecurityEvent`|
|VM Linux Syslogs|`Syslog`|

List of logs and their purposes:  https://docs.microsoft.com/en-us/azure/azure-monitor/reference/tables/tables-category

## Command Summary

Note:  Lists of time formatting characters, valid datetime_part arguments, and comparison operators are found elsewhere in this document.

|Type|Commands|Example|
|-----|-----|-----|
|Tabular|\<tableName\>|`AzureActivity`|
|Tabular|search|`//Search for a specific value (very resource intensive).`<br>`search in (AzureActivity) "error" and ("privateDnsZones" or "virtualMachines")`|
|Tabular|workspace()|`//Reference a table in another Log Analytics workspace.`<br>`workspace('WorkspaceName').TableName`|
|Filtering|where|`//Filters records by values in one or more columns.  A time-based filter should always be first.`<br>`AzureActivity \| where TimeGenerated >= ago(7d)`|
|Filtering|take|`//Return X number of records, chosen at random.  Great for quickly testing a query works before using the whole dataset.`<br>`AzureActivity \| take 10`|
|Filtering|project|`//Limit which columns are output, to eliminate unneeded columns.`<br>`AzureActivity \| project OperationName`|
|Filtering|project-away|`//Removes the specified columns, returning only the remaining ones.`<br>`AzureActivity \| project-away OperationName`|
|Filtering|distinct|`//Returns only the specified columns, and only once for each unique combination.`<br>`AzureActivity \| distinct OperationName, ActivityStatus`|
|Filtering|top|`//Returns X number of rows from the top of the table.  Should be the last filter run, after the table is sorted appropriately.`<br>`AzureActivity \| top 10 by OperationName`|
|Table Formatting|extend|`//Adds a column and sets its value for each record.`<br>`AzureActivity \| extend Action = tostring(todynamic(Authorization).action)`|
|Table Formatting|sort|`//Sorts records by the values found in a column.`<br>`AzureActivity \| sort by TimeGenerated desc nulls first `|
|Table Formatting|summarize|`//Summarize data, such as a count of the number of records for each value found in a column.`<br>`AzureActivity \| summarize count() by OperationName`|
|Table Formatting|render|`//Creates a visualization of the table.`<br>`AzureActivity \| summarize count() by OperationName \| render columnchart `|
|Table Formatting|count|`//Counts something, such as the number of records returned.`<br>`AzureActivity \| count`|
|Scalar Data Type|datetime|`//TimeGenerated is a datetime data type.`<br>`AzureActivity \| project TimeGenerated`|
|Scalar Data Type|timespan|`//Outputs a timespan data type.`<br>`AzureActivity \| project HowLongAgo = (now() - TimeGenerated)`|
|Scalar Data Type|numeric|`//Outputs a numeric data type.`<br>`AzureActivity \| project HowLongAgoInHours = ((now() - TimeGenerated)/1h)`|
|Scalar|now()|`//Returns current datetime.`<br>`AzureActivity \| where ExpirationTime < now()`|
|Scalar|ago()|`//Returns datetime of a specified point relative to the current time.`<br>`AzureActivity \| where TimeGenerated >= ago(7d)`|
|Scalar|between|`//Returns a timespan value.`<br>`AzureActivity \| where TimeGenerated between (ago(7d) .. ago(2d))`|
|Scalar|startofday()<br>startofweek()<br>startofmonth()<br>startofyear()|`//Returns a datetime value at the start of the indicated period.`<br>`AzureActivity \| where TimeGenerated >= startofday(now())`|
|Scalar|endofday()<br>endofweek()<br>endofmonth()<br>endofyear()|`//Returns a datetime value at the end of the indicated period.`<br>`AzureActivity \| where TimeGenerated > endofday(datetime(2020-01-01))`|
|Scalar|format_datetime()<br>format_timespan()|`//`<br>`AzureActivity \| project ReadableTime=format_datetime(TimeGenerated, "y-M-d")`|
|Scalar|datetime_part()|`//Returns only part of a datetime value, such as just the year.`<br>`AzureActivity \| project Year = datetime_part("year", TimeGenerated)`|
|Scalar|extract()|`//Extracts anything matching a regex pattern from a surrounding string.`<br>`AzureActivity \| project StorageOperation = extract('Microsoft.Storage/storageAccounts/([-/a-zA-Z0-9]+)', 1, OperationName) \| distinct StorageOperation`|
|Scalar|parse|`//Parses strings to return substrings based on surrounding text.`<br>`AzureActivity \| parse OperationName with "Microsoft.Storage/" StorageOperation \| distinct StorageOperation`|
|Scalar|split()|`//Creates a new column which contains an array of values derived from a string found in the reference column, split by a specified character.`<br>`AzureActivity \| project OperationNameParts = split(OperationName, "/")`|
|Scalar|strcat()|`//Concatenates values together to form a new string.`<br>`AzureActivity \| project LevelStatus = strcat(Level, " - ", ActivityStatus)`|
|Scalar|sort|`//Sorts by values in one or more columns, starting with the highest precedence.`<br>`AzureActivity \| sort by OperationName, Level, ActivityStatus`|
|Scalar|iif()|`//Returns one of two values, depending on whether an evaluated statement returns true or false.`<br>`AzureActivity \| extend Status = iif( ActivityStatus == "Failed", "Problem!", "All good." )`|
|Scalar|case()|`//Returns a value, depending on the first statement to evaluate true, with a default value if none do.`<br>`AzureActivity \| extend Status = case( ActivityStatus == "Failed", "Problem!", ActivityStatus == "Accepted", "Okay.", "All good." )`|
|Scalar|isempty()|`//Returns true if a value is empty.`<br>`AzureActivity \| where isempty(OperationName) \| count`|
|Scalar|isnull()|`//Returns true if a value is null.`<br>`AzureActivity \| where isnull(OperationName) \| count`|
|Scalar|print|`//Returns a value.  Useful  for troubleshooting a query.`<br>`print now()`|
|Advanced - Tabular and Setup|let|`//Defines a variable and its value.  Must end with a semi-colon.`<br>`let subQuery = AzureActivity \| where TimeGenerated >= ago(1h);`|
|Advanced - Tabular and Setup|datatable()|`//`<br>`let MyLookupTable = datatable(IntCol:int, DateTimeCol:datetime, StringCol:string) [1, datetime(2020-01-01), 'Month 1', 2, datetime(2020-02-01), 'Month 2']; MyLookupTable`|
|Advanced - Tabular and Setup|join|`//`<br>`let a = datatable(Col1:int, Col2:string, Col3:datetime)[`<br>&nbsp;&nbsp;`  10,"Breakfast",datetime(2019-01-01),`<br>&nbsp;&nbsp;`  20,"Lunch",datetime(2019-11-01),`<br>&nbsp;&nbsp;`  10,"Snack",datetime(2018-04-01)`<br>`];`<br>`let b = datatable(Col1:int, Col2:string)[`<br>&nbsp;&nbsp;`  10,"Breakfast",`<br>&nbsp;&nbsp;`  30,"Dinner",`<br>&nbsp;&nbsp;`  10,"Snack"`<br>`];`<br>`a \| join kind=inner (b) on Col1`|
|Advanced - Tabular and Setup|union|`//`<br>`let a = datatable(Col1:int, Col2:string, Col3:datetime)[`<br>&nbsp;&nbsp;`  10,"Breakfast",datetime(2019-01-01),`<br>&nbsp;&nbsp;`  20,"Lunch",datetime(2019-11-01),`<br>&nbsp;&nbsp;`  10,"Snack",datetime(2018-04-01)`<br>`];`<br>`let b = datatable(Col1:int, Col2:string)[`<br>&nbsp;&nbsp;`  10,"Breakfast",`<br>&nbsp;&nbsp;`  30,"Dinner",`<br>&nbsp;&nbsp;`  10,"Snack"`<br>`];`<br>`a \| union kind=inner (b)`|
|Advanced - Tabular and Setup|materialize()|`//`<br>`let MyTable1 = materialize( AzureActivity \| where TimeGenerated >= ago(3h) );`<br>`let MyTable2 = materialize( AzureMetrics \| where TimeGenerated >= ago(3h) );`<br>`MyTable1 \| union kind=inner (MyTable2)`|
|Advanced - Tabular and Setup|pivot()|`//Pivots the values of one column into column names, and then summarizes something else for each of them.`<br>`Event \| project Computer, EventLevelName \| evaluate pivot(EventLevelName) \| sort by Computer`|
|Advanced - Searches|any()|`//Retrieve random record`<br>`AzureActivity \| summarize any(*)`|
|Advanced - Searches|arg_max()<br>arg_min()|`//Return all rows with the largest value in the CounterValue column for each value in the CounterName column`<br>`Perf \| summarize arg_max(CounterValue, *) by CounterName \| sort by CounterName asc`|
|Advanced - Searches|countif()|`//Returns a count of how many rows have a CounterName that has the word "Disk" in it, and lists a "0" count for all other CounterName values`<br>`Perf \| summarize MyCount = countif(CounterName has "Disk") by CounterName`|
|Advanced - Searches|dcount()|`//Estimates the number of values and is much faster than a true count.`<br>`Event \| summarize dcount(EventID, 1) by Computer`|
|Advanced - Searches|dcountif()|`//Same as dcount, but only counts values if they meet the comparison provided in the second argument.`<br>`Event \| summarize dcountif( EventID, EventID in (1000, 1005, 1021, 2008), 0) by Computer`|
|Advanced - Searches|distinct|`//Returns only the columns specified, with one row for each distinct combination of values in those columns.`<br>`AzureActivity \| distinct Level, ActivityStatus`|
|Advanced - Searches|makeset()|`//Creates a JSON-formatted array of values, excluding duplicates.`<br>`AzureActivity \| summarize Callers=makeset(Caller) by OperationName`|
|Advanced - Searches|makelist()|`//Creates a JSON-formatted array of values, keeping duplicates.`<br>`AzureActivity \| summarize Callers=makelist(Caller) by OperationName`|
|Advanced - Searches|mvexpand|`//Takes a set or list, like the ones generated by makeset and makelist, and expands the JSON-formatted array contents back out into individual rows.`<br>`AzureActivity \| summarize Callers = makeset(Caller) by OperationName \| mvexpand Callers`|
|Advanced - Searches|max<br>min|`//Returns the maximum or minimum value from a column.  For datetime values, returns the latest or earliest value.  For strings returns the last or first alphabetically.`<br>`AzureActivity \| summarize max(EventSubmissionTimestamp)`|
|Advanced - Searches|percentiles()|`//Returns the values for the percentiles provided.`<br>`Perf \| where CounterName == "Disk Transfers/sec" and CounterValue > 0 \| summarize percentiles(CounterValue, 5, 50, 95) by Computer`|
|Advanced - Searches|prev()<br>next()|`//Returns a value from a column in the previous or next row.  Row set must be serialized first.  Sort order is important.  If there is no previous or next row, nothing is returned.`<br>`let SomeData = datatable ( Index:int, ExampleText:string )[`<br>&nbsp;&nbsp;`1, "Value 01",`<br>&nbsp;&nbsp;`2, "Value 02"`<br>`];`<br>`SomeData \| serialize \| extend PreviousValue = strcat("Previous Value from ExampleText column was ", prev(ExampleText))`|
|Advanced - Searches|sum|`//Provides the sum (total) of all values in a column.  Value type must be long, integer, double, datetime, timespan, or decimal.`<br>`Perf \| where CounterName == "Bytes Received/sec" \| summarize sum(CounterValue)`|
|Advanced - Searches|sumif|`//Does the same thing as sum, but only for rows where the second argument evaluates to true.`<br>`Perf \| summarize sumif(CounterValue, CounterName == "Bytes Received/sec")`|
|Advanced - Searches|top-nested|`//Similar to "top" but supports nesting.  So, for example, if you want the top 3 values from one column for each of the top 3 values of another column.`<br>`Perf`<br>`\| top-nested 3 of Computer with others="Other Computers" by RecordCount=count(),`<br>&nbsp;&nbsp;`top-nested 3 of ObjectName by ObjectNameCount=count(),`<br>&nbsp;&nbsp;`top-nested 2 of CounterName by MaxCounterValue=max(CounterValue)`|
|Advanced - Searches|parse_json()<br>todynamic()|`//Parses a JSON-formatted string, making its contents available for extraction.`<br>`//If a key within the JSON object contains spaces or special characters, it must be surrounded with brackets and single quotes:  ['property name']`<br>`AzureActivity \| project Action = tostring(todynamic(Authorization).action)`|
|Advanced - Searches|tostring()|`//Converts another data type to a string.`<br>`AzureActivity \| project Action = tostring(todynamic(Authorization).action)`|

# Tabular Expression Statements

Queries typically begin with data from one or more existing tables.  There are three primary ways to reference data from these tables:  via the table name, by referencing a table in another workspace, and/or searching across multiple tables.
<hr>

## `TableName` – Retrieves the contents of a specific table from within the current workspace

Retrieve the contents of the "Event" table:
`Event`
<hr>

## `search` - Finds values across one or more tables.

Search in a specific table:

```
search in (Event) "error" and ("register" or "marshal*")
| take 100
```

Search all tables and summarize by which tables the results are found in:

```
search "error"
| summarize count() by $table //count() is optional
```

Search for a specific value in any column of the "Event" table:

```
Event
| search "searchString"
```

<hr>

## `workspace('WorkspaceName').TableName` - Retrieves the contents of a table from another workspace

- This may be used when the data needed by a single query exists in more than one workspace.
- An example of when and how to use this is provided later in this document.
<hr>

# Common Table Formatting Operators

The following commands are very commonly used and will make up the majority of the commands you need to know in order to effectively perform Log Analytics and Application Insights queries using Kusto.

## `where` - Filters rows (records) based on the values found in each row's columns

- Filters should be defined as early in a query as possible.
- A DateTime filter should be the first of these, as Azure is optimized to filter by DateTime.
- Where possible, you should filter on table columns and not on calculated columns, to improve performance.

### Example 1

Returns records from the SecurityEvent table within the past week, but only ones where the value of the property "Level" is 8 and where the value of property "EventID" is 4672:
```
SecurityEvent
| where TimeGenerated >= ago(7d)
| where Level == 8 and EventID == 4672
```
### Example 2

Accomplishes the same thing as the previous example, but by using separate "where" commands rather than the "and" operator:
```
SecurityEvent
| where TimeGenerated >= ago(7d)
| where Level == 8
| where EventID == 4672
```
<hr>

## `project` and `project-away` - Filters columns by column name

- One of these two operators should be used as early in the query, after your filters, as possible in order to restrict the number of columns (and therefore data) you're having to subsequently process.
- The project operator defines which columns you want to keep, whereas the project-away operator defines which columns you want to remove.  You should use whichever one requires the shortest list.
- In more complex queries, you may to use one or both of these operators more than once, in instances where a column is needed early in the query, but not required later in the query.

### Example 1

**Input Table**

|TimeGenerated|CounterName|CounterValue|Computer|Category|SubCategory|Id|Message|
|----|----|----|----|----|----|----|----|
|2019-01-01 12:00:00.000|CPU|47|VM01|Performance|Processor|7427168724738|null|
|2019-01-01 12:01:00.000|CPU|28|VM01|Performance|Processor|9327423943874|null|

**Query**

```
tableName
| project-away Category, SubCategory
```

**Output Table**

|TimeGenerated|CounterName|CounterValue|Computer|Id|Message|
|----|----|----|----|----|----|
|2019-01-01 12:00:00.000|CPU|47|VM01|7427168724738|null|
|2019-01-01 12:01:00.000|CPU|28|VM01|9327423943874|null|

### Example 2

**Input Table**

|TimeGenerated|CounterName|CounterValue|Computer|Category|SubCategory|Id|Message|
|----|----|----|----|----|----|----|----|
|2019-01-01 12:00:00.000|CPU|47|VM01|Performance|Processor|7427168724738|null|
|2019-01-01 12:01:00.000|CPU|28|VM01|Performance|Processor|9327423943874|null|

**Query**

```
tableName
| project TimeGenerated, CounterValue
```

**Output Table**

|TimeGenerated|CounterValue|
|----|----|
|2019-01-01 12:00:00.000|47|
|2019-01-01 12:01:00.000|28|

## `distinct` - Generates a list of de-duplicated (de-duped) values

- From the source data, this command outputs a new table containing only one row for each unique combination of values found based on the column names specified.
- The more distinct (unique) combinations there are, the longer the query will take to run.  So specifying more columns increases the query run time.

### Example

**Description**

From the Event table, generate a list of each unique combination of Computer and EventLevelName, then return only 4 of those at random:

**Query**

```
Event
| distinct Computer, EventLevelName
| take 4
```

**Example Output**

|Computer|EventLevelName|
|:---|:---|
|TestVM1.orgname.local|Warning|
|SomeOtherVM.orgname.local|Information|
|aNewVM.orgname.local|Warning|
|SupportVM.orgname.local|Warning|

## `top` - Returns the top rows based on the values found within a column

- Though this is a form of filter, you may want to run other filters first because the "top" operator has to first sort all of the records fed into it before it filters them down.

### Example

**Description**

Returns the top 20 rows based on sorting on the TimeGenerated column descending (from most recent to least).  Therefore, this example query would return the 20 most recent entries.

**Query**

```
TableName
| top 20 by TimeGenerated desc
```

## `extend` - Extends the output to include a new column (property) and assigns it a friendly name

### Example

Here we take the top 4 records by time generated from the SecurityEvent table and we create a new "EventCode" column and use the substring function to get part of the Activity property from each:
```
SecurityEvent
| top 4 by TimeGenerated
| extend EventCode=substring(Activity, 0, 4)
| project TimeGenerated, EventCode, Account, AccountType, Computer
```

**Example Output**

|TimeGenerated [Local Time]|EventCode|Account|AccountType|Computer|
|:---|:---|:---|:---|:---|
|12/3/2019, 1:19:29.007 PM|4688|ORGNAME\DC3$|Machine|DC3.orgname.local|
|12/3/2019, 1:19:29.007 PM|8002|NT AUTHORITY\SYSTEM|User|DC3.orgname.local|
|12/3/2019, 1:19:29.027 PM|8002|NT AUTHORITY\SYSTEM|User|DC3.orgname.local|
|12/3/2019, 1:19:29.027 PM|4688|ORGNAME\DC3$|Machine|DC3.orgname.local|

<hr>

## `take` - Limits the number of records returned, chosen <u>at random</u>

- The take operator should be used the first time you run a new query:
  - To limit the possible results
  - To confirm your query works correctly
  - To limit the amount of data that needs to be handled

### Example

Search all rows in the Event table for values that end with ".com", but return only 100 of them, chosen at random:
```
search in (Event) "*.com"
| take 100
```
<hr>

## `sort` - Sorts the output

- Sorting is performed based on the values found in one or more columns.

### Example

Returns records from the Event table and sorts the output by the time they were generated, in descending order (i.e. starting with the most recent), and placing those without a "TimeGenerated" value last:

```
Event
| sort by TimeGenerated desc nulls last
```

<hr>

## `summarize` - Summarizes the returned records

- Summarizes based on the values found in one or more columns.

### Example 1

**Description**

Summarize the AzureActivity table by providing the maximum (latest/most recent) value for TimeGenerated for each value of OperationName.  In other words, this returns the last date and time that each operation type (by name) occurred in the source data.

**Query**

```
AzureActivity
| summarize max(TimeGenerated) by OperationName
```

**Example Output**

|OperationName|max_TimeGenerated [Local Time]|
|:---|:---|
|Microsoft.Automation/automationAccounts/variables/write|12/2/2019, 12:12:38.972 PM|
|Microsoft.Compute/register/action|12/2/2019, 12:42:58.311 PM|
|Microsoft.Network/register/action|12/2/2019, 12:42:59.987 PM|
|Microsoft.Storage/register/action|12/2/2019, 12:43:01.673 PM|
|Microsoft.Compute/snapshots/beginGetAccess/action|12/2/2019, 12:49:48.578 PM|

### Example 2

**Description**

Filter the Perf table by the values in three different columns, and then summarize by the average of the values found in the CounterValue column, as grouped into 1-hour-long periods based on the time they were generated. (e.g. 6 to 6:59 am, 7 to 7:59 am, etc.)

**Query**

```
Perf
| where TimeGenerated > ago(7d)
| where Computer == "VMName"
| where CounterName == "CounterName"
| summarize avg(CounterValue) by bin(TimeGenerated, 1h)
```

**Example Output**

|TimeGenerated [Local Time]|avg_CounterValue|
|:---|:---|
|12/3/2019, 10:00:00.000 AM|6,167.449|
|12/3/2019, 11:00:00.000 AM|6,274.258|
|12/3/2019, 12:00:00.000 PM|6,388.503|
|12/3/2019, 1:00:00.000 PM|6,243.208|<hr>

## `render` - Formats the output as a chart

- Types include barchart, piechart, timechart, areachart, and scatterchart

### Example 1

Takes data from the Perf table, filters by the values in two columns, summarizes the output by the average of the values in the CounterValue column for each 1-minute grouping of times found in the TimeGenerated column (renaming the resulting column "AggregatedValue"), and renders a time chart:

```
Perf
| where ( CounterName == "% Processor Time" ) and ( InstanceName == "_Total" )
| summarize AggregatedValue = avg(CounterValue) by bin(TimeGenerated, 1m), Computer
| render timechart
```

<hr>

## `count` - Returns a raw count of found records.

### Example

**Description**

Returns all rows in the Event table that contain "win" in the value of any columns, then returns a count of rows (records) found.

**Query**

```
search in (Event) "win" | count
```

**Example Output**

|Count|
|:---|
|69,113|

<hr>

# Scalar Operators

## DateTime and TimeSpan Operators

### `now()` - Returns the current datetime

Example:  `AzureActivity | where ExpirationTime < now()`
- Returns all rows where the ExpirationTime has already passed.

### `ago()` - Returns a datetime in the past or future relative to now

Example:  `AzureActivity | where TimeGenerated >= ago(7d)`
- Returns all rows where TimeGenerated is greater than or equal to (equal to or after) 1 week before "now".

### `between` - Specifies a range of datetimes

Example:  `AzureActivity | where TimeGenerated between (ago(7d) .. ago(2d))`
- Returns all rows where TimeGenerated is between 7 and 2 days ago.

### `startof...()`

Example:  `AzureActivity | where TimeGenerated >= startofday(now())`
- Returns all records that were generated today.

### `endof...()`

Example:  `AzureActivity | where TimeGenerated > endofday(datetime(2020-01-01))`
- Returns all records that were generated after the end of the day on January 1, 2020.

### `datetime`, `timespan`, and `numeric values`

Example:  `AzureActivity | project TimeGenerated`
- Returns the TimeGenerated column, which contains values of type <u>datetime</u>.

Example:  `AzureActivity | extend HowLongAgo = (now() - TimeGenerated)`
- Adds a column with a <u>timespan</u> value of how long ago an event was generated.

Example:  `AzureActivity | extend HowLongAgoInHours = ((now() - TimeGenerated)/1h)`
- Adds a column with a numeric (real) value of how long ago an event was generated, in number of hours.

### `format_datetime` and `format_timespan`

Example:  `AzureActivity | extend ReadableTime=format_datetime(TimeGenerated, "y-M-d")`
- Adds a new column named "ReadableTime" that displays the same value as is found in the Time Generated column, but formatted to show only the year, month, and day separated by hyphens.

#### Example

**Description**
Filters by only rows where TimeGenerated is between 7 and 2 days ago.  Then adds a column "TimeSince" of type timespan that has to total amount of time between the TimeGenerated and now.  Then adds another column "TimeGen" of type string that's formatted in an HH:mm:ss format to display the value from the TimeSince column.

**Query**

```
AzureActivity
| where TimeGenerated between (ago(7d) .. ago(2d))
| extend TimeSince = (now() - TimeGenerated)
| extend TimeGen = format_timespan(TimeSince, "HH:mm:ss")
| project TimeGenerated, TimeSince, TimeGen
| take 2
```

**Example Output**

|TimeGenerated|TimeSince|TimeGen|
|:---|:---|:---|
|11/30/2019, 10:42:16.466 PM|2.17:31:09.7227137|17:31:09|
|11/30/2019, 10:42:16.146 PM|2.17:31:10.0427137|17:31:10|

The list of available characters to set the format is as follows:

|Character|Data Displayed|
|:---|:---|
|d|Day, 1 to 31|
|dd|Day, 01 to 31|
|M|Month, 1 to 12|
|MM|Month, 01 to 12|
|y|Year, 0 to 9999|
|yy|Year, 00 to 9999|
|yyyy|Year, 0000 to 9999|
|h|Hour, 1 to 12|
|hh|Hour, 01 to 12|
|H|Hour, 1 to 23|
|HH|Hour, 01 to 23|
|m|Minute, 0 to 59|
|mm|Minute, 00 to 59|
|s|Second, 0 to 59|
|ss|Second, 00 to 59|
|tt|am/pm|
|f|subseconds, always displays at least a 0|
|F|subseconds, only displays if there's a value|
|ffff|subseconds to four digits|
|MM/dd/yyyy hh:mm:ss tt|05/22/2019 03:45:00 AM|
|MM/dd/yyyy HH:mm:ss| 05/22/2019 23:45:00|
|HH:mm:ss.ffff|21:35:00.0000|
|/ - : , . _ [ ] and space|Allowable separators|

### `datetime_part`

Example:  `TableName | project CounterName, CounterValue, Year=datetime_part("year", TimeGenerated)`
- Returns part of a datetime, such as a year, as a numeric value.
- Valid values for the first argument are:
  - year
  - quarter
  - month
  - weekOfYear
  - day
  - dayOfYear
  - hour
  - minute
  - second
  - millisecond
  - microsecond
  - nanosecond

## String Operators

### `extract` - Extract part of a string based on a regex match

Example:

``` c
AADAuditLogs_CL
| where TimeGenerated >= ago(365d)
| extend FinalName=extract('displayName=([-a-zA-Z0-9]+);', 1, initiatedBy_app_s)
| where FinalName endswith "Fairfax"
| project TimeGenerated, activityDateTime_t, activityDisplayName_s, FinalName
| sort by TimeGenerated desc
```

- Creates a new column named "FinalName", and sets its value to whatever is matched in the part of the RegEx argument that's contained within the parenthesis.  In this example all letters, numbers, and hyphens between "displayName" and ";"
- The second argument, an integer, determines how extract() functions.  If a 0 is specified, extract will return the entire match.  If a 1 or higher value is specified, extract() will return the first, second, etc. capture group (indicated with parenthesis "()") if there is more than one.

**Example Output**

|TimeGenerated [Local Time]|activityDateTime_t [Local Time]|activityDisplayName_s|FinalName|
|:---|:---|:---|:---|
|11/30/2019, 10:42:16.466 PM|11/30/2019, 9:41:11.462 PM|Remove eligible member from role|MS-PIM-Fairfax|
|11/30/2019, 10:42:16.146 PM|11/30/2019, 9:41:12.119 PM|Add member to role|MS-PIM-Fairfax|

### `parse` - Parses a string into separate strings in new columns

Example:

``` c
//Creates two new columns, "myEventCode" and "myEventMessage" and sets their values to the text found after "Event code: " and after " Event message: " respectively, as obtained from the PropertyName column.
TableName
| parse PropertyName with "Event code: " myEventCode " Event message: " myEventMessage
| project myEventCode, myEventMessage
```

**Example Output**

|PropertyName|myEventCode|myEventMessage|
|:---|:---|:---|
|Event code: 2789 Event message: File not found|2789|File not found|

### `todynamic()` / `parse_json()` / `toobject()` / `tostring()`

The `todynamic()` and `parse_json()` functions convert a JSON-formatted string into a dynamic data type.

### `split`

``` c
// Creates a new column which contains an array of values derived from a string found in the reference column, split by a specified character.  For example "server.orgname.us" split on the "." character would result in an array of three strings:  "server", "orgname", and "us".
TableName | extend SplitOutput = split(Path, "\\")
// In the above example a double reverse solidus (double backslash) is used because it is
// a control character and must be escaped with a second reverse solidus.  With regular
// non-control characters, this is not required:
// Example:  `TableName | extend SplitOutput = split(URI, ".")
```



### Miscellaneous String Operators

Examples:

|Example Query|Description|
|:---|:---|
|`TableName | where PropertyName contains "CPU"` |Returns true when the value in the PropertyName column contains the string "CPU" in either upper or lower case|
|`TableName | where PropertyName_cs contains "CPU"` |Returns true when the value in the PropertyName column contains the string "CPU" upper case only.  The _cs makes this logic case-sensitive.|
|`TableName | where PropertyName !contains "CPU"` |Returns true when the value in the PropertyName column <u>doesn't</u> contain the string "CPU" in either upper or lower case|
|`TableName | where PropertyName has "CPU"` |Returns true when the value in the PropertyName column contains the string "CPU" in either upper or lower case.  However, the "has" command has better performance than "contains".|
|`TableName | where PropertyName hasprefix "CPU"` |Returns true when the value in the PropertyName column starts with the string "CPU" in either upper or lower case|
|`TableName | where PropertyName in ("CPU", "Disk")` |Returns true when the value in the PropertyName column contains the string "CPU" or the string "Disk" in either upper or lower case|
|`TableName | where PropertyName !in ("CPU", "Disk")` |Returns true when the value in the PropertyName column doesn't the string "CPU" or the string "Disk" in either upper or lower case|

**Full List of Comparison Operators**

|Operator|Description|Case-Sensitive?|Example (yields true)|
|:---|:---|:---|:---|
|==|Equals|Yes|"aBc" == "aBc"|
|!=|Not equals|Yes|"abc" != "ABC"|
|=~|Equals|No|"abc" =~ "ABC"|
|!~|Not equals|No|"aBc" !~ "xyz"|
|has|Right-hand-side (RHS) is a whole term in left-hand-side (LHS)|No|"North America" has "america"|
|!has|RHS is not a full term in LHS|No|"North America" !has "amer"|
|has_cs|Right-hand-side (RHS) is a whole term in left-hand-side (LHS)|Yes|"North America" has_cs "America"|
|!has_cs|RHS is not a full term in LHS|Yes|"North America" !has_cs "amer"|
|hasprefix|RHS is a term prefix in LHS|No|"North America" hasprefix "ame"|
|!hasprefix|RHS is not a term prefix in LHS|No|"North America" !hasprefix "mer"|
|hasprefix_cs|RHS is a term prefix in LHS|Yes|"North America" hasprefix_cs "Ame"|
|!hasprefix_cs|RHS is not a term prefix in LHS|Yes|"North America" !hasprefix_cs "CA"|
|hassuffix|RHS is a term suffix in LHS|No|"North America" hassuffix "ica"|
|!hassuffix|RHS is not a term suffix in LHS|No|"North America" !hassuffix "americ"|
|hassuffix_cs|RHS is a term suffix in LHS|Yes|"North America" hassuffix_cs "ica"|
|!hassuffix_cs|RHS is not a term suffix in LHS|Yes|"North America" !hassuffix_cs "icA"|
|contains|RHS occurs as a subsequence of LHS|No|"FabriKam" contains "BRik"|
|!contains|RHS does not occur in LHS|No|"Fabrikam" !contains "xyz"|
|contains_cs|RHS occurs as a subsequence of LHS|Yes|"FabriKam" contains_cs "Kam"|
|!contains_cs|RHS does not occur in LHS|Yes|"Fabrikam" !contains_cs "Kam"|
|startswith|RHS is an initial subsequence of LHS|No|"Fabrikam" startswith "fab"|
|!startswith|RHS is not an initial subsequence of LHS|No|"Fabrikam" !startswith "kam"|
|startswith_cs|RHS is an initial subsequence of LHS|Yes|"Fabrikam" startswith_cs "Fab"|
|!startswith_cs|RHS is not an initial subsequence of LHS|Yes|"Fabrikam" !startswith_cs "fab"|
|endswith|RHS is a closing subsequence of LHS|No|"Fabrikam" endswith "Kam"|
|!endswith|RHS is not a closing subsequence of LHS|No|"Fabrikam" !endswith "brik"|
|endswith_cs|RHS is a closing subsequence of LHS|Yes|"Fabrikam" endswith "Kam"|
|!endswith_cs|RHS is not a closing subsequence of LHS|Yes|"Fabrikam" !endswith "brik"|
|matches regex|LHS contains a match for RHS|Yes|"Fabrikam" matches regex "b.*k"|
|in|Equals to one of the elements|Yes|"abc" in ("123", "345", "abc")|
|!in|Not equals to any of the elements|Yes|"bca" !in ("123", "345", "abc")|
|in~|Equals to one of the elements|No|"abc" in~ ("123", "345", "ABC")|
|!in~|Not equals to any of the elements|No|"bca" !in~ ("123", "345", "ABC")|
|has_any|Same as has but works on any of the elements|No|"North America" has_any("south", "north")|

Note:  LHS and RHS refer to "left-hand side" and "right-hand side", respectively.

### `strcat`

Example:  `TableName | extend CombinedString = strcat(Device, " - ", CounterName, " - ", CounterValue)`
- Creates a new column named "CombinedString" that includes the values from three existing columns, separated by spaces and hyphens.

**Example Output**

|Device|CounterName|CounterValue|CombinedString|
|:---|:---|:---|:---|
|myVM1|CPU %|57|myVM1 - CPU % - 57|
|myVM2|CPU %|38|myVM2 - CPU % - 38|

## Other

### `sort` - Sort by a column's values

Example:  `AzureActivity | project SubscriptionId, TimeGenerated | sort by SubscriptionId, TimeGenerated`
- Sorts the rows of the output table based on the values found in one or more columns.  When multiple columns are specified, the highest priority is the one to the left, and the lowest to the right.

**Example Output**

|TimeGenerated|SubscriptionId|
|:---|:---|
|11/30/2019, 10:42:16.466 PM|a1234567-8901-234b-56c7-d89e0f12a345|
|11/31/2019, 7:15:28.546 PM|a1234567-8901-234b-56c7-d89e0f12a345|
|11/30/2019, 10:42:16.466 PM|b2345678-9012-345c-67d8-e90f1a23b456|

### `iif`

Example:  `TableName | where CounterName == "% Free Space" | extend FreeState = iif( CounterValue < 50, "You have issues!", "You're good to go." )`
- Returns one value if a statement evaluates "true" and a different value if it evaluates "false".  Same as the if/then/else statement in other languages.
- Output needs to be of the same type (datetime, numeric, string) in both cases.

### `case`

Example:  `TableName | extend FreeLevel = case( CounterValue < 10, "Critical", CounterValue < 30, "Caution", CounterValue < 50, "Informational", "All is okay." )`
- Returns a value based on multiple evaluation statements, based on the first true statement encountered.  Same as the Select Case command from other languages.
- Output needs to be of the same type (datetime, numeric, string) in all cases.

### `isempty` and `isnull`

Example:  `TableName | where isempty( InstanceName ) | count`
- Returns "true" if a value is empty or null, respectively.

### `print`

Examples:

`print now()`

`print 13*3`

`print "Message"`

`print OutputColumn=21/3`

- Returns exactly what's specified.  Usually used for constructing and troubleshooting queries.

# Advanced Expressions - Tabular and Setup

## `let`

Examples:

`let maximumValue = 500;`

`let subQuery = AzureActivity | where TimeGenerated >= ago(1h);`

- Defines a variable and its value.
- Each `let` command must be followed by a semi-colon.
- The value can itself be another query.  If running the same sub-query multiple times in your overall query, use the `materialize` command:

`let subQuery = materialize(AzureActivity | where TimeGenerated >= ago(1h);)`

## `datatable`

Example:

```
let MyLookupTable = datatable(IntCol:int, DateTimeCol:datetime, StringCol:string) [
    1, datetime(2020-01-01), 'Month 1',
    2, datetime(2020-02-01), 'Month 2'
];
MyLookupTable
```

- Useful for testing, lookup tables, and other purposes.  One example as a lookup table would be to convert GUIDs to human-readable names.

## `join`

- Merges the rows and columns from two tables.  How this is accomplished depends on the type of join (default for Log Analytics is `innerunique`).
- Example when the join column has the same name in both tables:

`AzureActivity | join (Perf) on TimeGenerated`

- Example when the join column has a different name in both tables, the initial table is called `$left` and the second table is called `$right`:

`LeftTable | join (RightTable) on $left.TimeGenerated == $right.EventTime`

- Can also be used to combine tables from multiple workspaces, for example:

```
let RightTable = workspace('OtherWorkspaceName').TableName;
LeftTable | join (RightTable) on TimeGenerated
```

### Join Types
- To see the effect of each of these, run the following query and try changing the type to see what output is generated based on the provided input tables:

```
let a = datatable(Col1:int, Col2:string, Col3:datetime)[
  10,"Breakfast",datetime(2019-01-01),
  20,"Lunch",datetime(2019-11-01),
  10,"Snack",datetime(2018-04-01)
];
let b = datatable(Col1:int, Col2:string)[
  10,"Breakfast",
  30,"Dinner",
  10,"Snack"
];
a | join kind=inner (b) on Col1
```

**Base types**

- inner - Matches only
- outer - Matches and non-matches
- anti - Non-matches only
- semi - Return one side only

|Join Type|Effect|
|:---|:---|
|`innerunique`<br>(Log Analytics default)|Left rows are de-duplicated at random based on the "on" key (Col1 in the example above).  That randomly-chosen row on the left is then combined with each matching instance on the right.  The example above would generate two rows--One of the rows from the left table with a 10 in the Col1 column, chosen at random, combined with each of its matches from the right table (1 * 2 = 2).|
|`inner`<br>(SQL default)|There will be a row in the output for <u>every</u> matching row on left and right.  The example above would generate four output rows--Each of the two rows from the left table with a 10 in its Col1 column, combined with each of the two rows from the right table that they match (2 * 2 = 4).|
|`fullouter`|Same as inner, but also returns rows on the left and on the right that don't have matches on the opposite side.  The example above would generate six output rows--the four that an inner join would return, plus the left row with 20 in Col1 and the right row with 30 in Col1.<br>**Least performant, as maxium number of rows are returned.**|
|`leftouter`|Same as fullouter, except non-matching rows from the right side are not returned.  So each matching combination of left and right is returned, plus each non-matching row from the left is returned.  The example above would generate five output rows--the same four that inner would return, plus the row from the left table with 20 in Col1.|
|`leftanti` or<br>`leftantisemi`|Only returns rows from the left table that **do not** have a match on the right.<br>Useful for finding missing data.  The example above would return only the row with 20 in Col1, because it's in the left table and it doesn't match anything on the right.|
|`leftsemi`|Returns rows who have a match on both sides, but only includes the columns from the left side.<br>Useful for ensuring the data exists in both tables, but you only want the info from one of them.|
|`rightouter`|Reverse of leftouter.|
|`rightanti` or<br>`rightantisemi`|Reverse of leftanti.|
|`rightsemi`|Reverse of leftsemi.|

## `union`

Example: `LeftTable | union RightTable`

- Like `join`, this expression joins two tables together.  But instead of combining rows, `union` outputs a single row for each input row from each table.
- Kinds are `inner` and `outer`:

|Kind|Description|
|:---|:---|
|`inner`|Only columns common to both tables are returned.|
|`outer`|All columns are returned.  For each row, any columns not present in the source table for that row will have their value set to `null`.|

Other Examples:

- Adds a column "SourceTable" and provides the name of the source table for each row:

`LeftTable | union withsource="SourceTable" RightTable`

- Combines all records from the left table with filtered records from the right table:

`LeftTable | union kind=outer (RightTable | where TimeGenerated >= ago(7d) )`

- Combines three tables, two of which are first filtered:

`union withsource="SourceTable" ( Table1 | where TimeGenerated >= ago(30d)), Table2, (Table3 | where TimeGenerated >= ago(7d))`

- You can use the following example to see the difference between `inner` and `outer` types:

```
let a = datatable(Col1:int, Col2:string, Col3:datetime)[
  10,"Breakfast",datetime(2019-01-01),
  20,"Lunch",datetime(2019-11-01),
  10,"Snack",datetime(2018-04-01)
];
let b = datatable(Col1:int, Col2:string)[
  10,"Breakfast",
  30,"Dinner",
  10,"Snack"
];
a | union kind=outer b
```

## `materialize`

Example:

```
let MyTable = materialize( AzureActivity | where TimeGenerated >= ago(7d) );
MyTable
| sort by TimeGenerated asc nulls last
| project Caller, TimeGenerated, OperationName, ActivityStatus
```

- Takes a snapshot of a table (pre- or post-query) and doesn't allow the contents to change for the duration of subsequent queries.
- Prevents data from changing results while queries are running.

# Advanced Expressions - Log Searches

## `any`

``` c
//Retrieves a random row.
TableName | summarize any(*)
```


## `arg_max()` and `arg_min()`

Examples:

``` c
//Return row with the largest value in the CounterValue column:
TableName | summarize arg_max(CounterValue, *)
```

``` c
//Return all rows with the largest value in the CounterValue column for each value in the CounterName column:
TableName | summarize arg_max(CounterValue, *) by CounterName | sort by CounterName asc
```

``` c
// Find out most recent heartbeat by computer, then discard the ones that are not "down" based on datetime.
Heartbeat
// First, limit data returned to the last 24 hours only, to improve query performance and to avoid picking up records of VMs that were up, but deleted days, weeks, or months ago:
| where TimeGenerated >= ago(24h)
// Then limit data returned by column, by discarding unneeded ones, to greatly improve query performance:
| project TimeGenerated, Computer, _ResourceId
// Then rename columns as desired:
| project-rename Node = Computer, Time = TimeGenerated
//Then grab the most recent heartbeat for each computer:
| summarize arg_max(Time, *) by Node
//Then filter out the ones where their most recent heartbeat is good
| where Time <= ago(5m)
// Then add static columns if desired:
| extend Alert_Group = "VM", Alert_Key = "xxxxxxxxxxxxxx", Summary = "VM has no heartbeat in last 6 minutes"
// The result is one record for each VM that has a heartbeat within the past 24 hours, but not within the past 5 minutes.
```

## `countif()`

``` c
//Returns a count of how many rows have a CounterName that has the word "Disk" in it, and lists a "0" count for all other CounterName values.
Perf | summarize MyCount = countif(CounterName has "Disk") by CounterName | sort by CounterName asc
```

Alternative to using `countif` that leaves out "0" counts:

`Perf | where CounterName has "Disk" | summarize count() by CounterName | sort by CounterName asc`

## `dcount()`

``` c
//Estimates the number of values and is much faster than a true count.
//The second argument determines the accuracy of the estimate:
//  0 - Least accurate, 1.6% error
//  1 - Default, balances accuracy and speed, 0.8% error level
//  2 - Accurate but slow, 0.4% error
//  3 - Extra accurate but slowest, 0.28% error level
Event | summarize dcount(EventID, 0) by Computer
```

## `dcountif()`

``` c
// Same as dcount, but only counts values if they meet the comparison provided in the second argument.
// The third argument determines the accuracy of the estimate:
//   0 - Least accurate, 1.6% error
//   1 - Default, balances accuracy and time, 0.8% error level
//   2 - Accurate but slow, 0.4% error
Event | summarize dcountif( EventID, EventID in (1000, 1005, 1021, 2008), 0) by Computer
```

``` c
// Same as dcount, but only counts values if they meet the comparison provided in the second argument.
// The third argument determines the accuracy of the estimate:
//   0 - Least accurate, 1.6% error
//   1 - Default, balances accuracy and time, 0.8% error level
//   2 - Accurate but slow, 0.4% error
Event | summarize dcountif( EventID, EventID in (1000, 1005, 1021, 2008), 0) by Computer
```

``` c
// Returns only the columns specified, with one row for each distinct combination of values in those columns.
Perf | distinct Computer,CounterName
```

## `makeset()` and `makelist()`

``` c
//Creates a JSON-formatted array of values.
//makeset() removes duplicates, but makelist() leaves duplicate values in the output.
AzureActivity | summarize Callers=makeset(Caller) by OperationName
```

**Example Output**

|OperationName|Callers|
|:---|:---|
|Microsoft.Compute/virtualMachines/write|["Person1@orgname.us","Person2@orgname.us"]|
|Microsoft.Authorization/policies/audit/action|["Person1@orgname.us"]|

## `mvexpand`

``` c
//Takes a set or list, like the ones generated by makeset and makelist, and expands the JSON-formatted array contents back out into individual rows.
AzureActivity | summarize Callers = makeset(Caller) by OperationName | mvexpand Callers
```

**Example Output**

|OperationName|Callers|
|:---|:---|
|Microsoft.Compute/virtualMachines/write|Person1@orgname.us|
|Microsoft.Compute/virtualMachines/write|Person2@orgname.us|
|Microsoft.Authorization/policies/audit/action|Person1@orgname.us|

## `max` and `min`

``` c
//Returns the maximum or minimum value from a column.  For datetime values, returns the latest or earliest value.  For strings returns the last or first alphabetically.
AzureActivity | summarize max(EventSubmissionTimestamp)
```

## `percentiles`

Example:

``` c
//Returns the values for the xth percentiles provided.  In this example, returns the CounterValue column 5th, 50th, and 95th percentile values by Computer name.  So if the resulting "percentile_CounterValue_95" column lists 97.3 for the value of Computer1, then that means Computer1 is below that value 95% of the time, and above it 5% of the time.
Perf
| where TimeGenerated >= ago(1d)
| where CounterName == "Disk Transfers/sec"
| where CounterValue > 0
| summarize percentiles(CounterValue, 5, 50, 95) by Computer
| sort by percentile_CounterValue_95 desc
```

## `pivot`

### Example 1

**Input Table**

|Day|Network|User|Event|
|-----|-----|-----|-----|
|Tuesday|Internal|Joe|Login|
|Tuesday|Internal|Sam|Refresh|
|Friday|External|Joe|Logoff|
|Friday|Internal|Sam|Login|
|Friday|External|Alice|Refresh|
|Friday|External|James|Refresh|

**Command**

``` c
//*For each combination of Day and Network, pivot the values from the Event column up
//into their own columns, then count the distinct users associated with each
//combination of Day, Network, and each of the new columns.*/
Table
| evaluate pivot(Event, dcount(User), Day, Network)
```

**Output Table**

|Day|Network|Login|Refresh|Logoff|
|-----|-----|-----|-----|-----|
|Tuesday|Internal|1|1|0|
|Friday|External|0|2|1|
|Friday|Internal|1|0|0|

### Example 2
```sql
//*In this example, the command pivots the values of EventLevelName into column names, and then reports counts for each of them by each computer.  If we instead did a summarize count() by Computer, EventLevelName, then there would be a separate line for each combination of Computer and EventLevelName.*/
Event
| project Computer, EventLevelName
| evaluate pivot(EventLevelName)
| sort by Computer
```

### Example 3

``` c
AzureActivity
| where TimeGenerated >= ago(1d)
| project Day = bin(TimeGenerated, 1d), Caller, Category, Level
| evaluate pivot(Category, dcount(Caller), Day, Level)
```

## `prev` and `next`

``` c
//*Returns a value from a column in the previous or next row.
//Row set must be serialized first.
//Sort order is important.
//If there is no previous or next row, nothing is returned.*/
let SomeData = datatable ( Index:int, ExampleText:string )[
  1, "Value 01",
  2, "Value 02"
];
SomeData | serialize | extend PreviousValue = strcat("Previous Value from ExampleText column was ", prev(ExampleText))
```

## `sum`

``` c
//Provides the sum (total) of all values in a column.  Value type must be long, integer, double, datetime, timespan, or decimal.
Perf | where CounterName == "Bytes Received/sec" | summarize sum(CounterValue)
```


## `sumif`

``` c
//Does the same thing as sum, but only for rows where the second argument evaluates to true.
Perf | summarize sumif(CounterValue, CounterName == "Bytes Received/sec")
```


## `top-nested`

```
//Similar to "top" but supports nesting.  So, for example, if you want the top 3 values from one column for each of the top 3 values of another column.
Perf
| where TimeGenerated >= ago(1d)
| top-nested 3 of Computer with others="Other Computers" by RecordCount=count(),
  top-nested 3 of ObjectName by ObjectNameCount=count(),
  top-nested 2 of CounterName by MaxCounterValue=max(CounterValue)
```

## `parse_json` and `tostring`

Note:  `parse_json` is an alias for `todynamic`

The use of "parse_json" and "tostring" may be necessary to access sub-properties of a record.  For example:

```
AzureActivity
| where OperationName == "Microsoft.Authorization/policies/deny/action" 
| where parse_json(Properties).isComplianceCheck == "True"
| where parse_json(tostring(parse_json(Properties).policies))[0].policyDefinitionId == "/providers/Microsoft.Management/managementgroups/c3456789-0123-456d-78e9-f01a2b34c567/providers/Microsoft.Authorization/policyDefinitions/Deny-rg-required-tags/"
```
1.	First, we're looking at the value of the "isComplianceCheck" key within the "Properties" property, which is a JSON object.  As such, we have to use the "parse_json" keyword to parse it and obtain this information.
2.	Additionally, the AzureActivity record we're looking for has additional information within "properties", then within "policies", which is an array, then within the first item in the array, which is index 0, then the value of the policyDefinitionId key.
3.	In this example's second "where" statement, the query is processed starting with the inner-most parenthesis:
  - The code above parses "Properties" as the JSON object it is, and specifically references the "policies" array within it using dot notation
  - It then converts Properties.policies to a string.
  - It then references the key "policyDefinitionId" within the index 0 location of the array.

To see the kinds of records that this command is meant to parse with the final "where" statement, you can run the following query in your Log Analytics workspace:
```
AzureActivity
| where OperationName == "Microsoft.Authorization/policies/deny/action" 
| where parse_json(Properties).isComplianceCheck == "True"
```

Some other examples:
``` c
// Here you access key:value pairs stored in string-formatted JSON
AzureActivity
| take 5
| extend ExtProps=todynamic(Authorization)
| project ExtProps['action'], ExtProps['scope']
```

``` c
// Here you use todynamic() to convert an object to the dynamic type so you can parse it.
// Then you use tostring() to convert the value of the referenced key to a string.
// Then you use project to output only a single column "Action" containing the action for each record.
AzureActivity
| take 5
| project Action = tostring(todynamic(Authorization).action)
```

``` c
// Here we reference an array instead of an object, and so must pass an array index value
// to indicate exactly which object in the array we want to reference.
SecurityAlert
| where TimeGenerated >= ago(365d)
| where AlertName has "SSH brute force"
| project Hostname = tostring(todynamic(Entities)[0].HostName), AzureID = tostring(todynamic(Entities)[0].AzureID)
```

``` c
// Here you do the same thing as the previous example, where you output values held within an object, 
// but because the key name in the object contains special characters (spaces) you have to surround
// the key name with ['']
SecurityAlert
| where TimeGenerated >= ago(365d)
| where AlertName has "SSH brute force"
| project Hostname = tostring(todynamic(Entities)[0].HostName), Attempts = tostring(todynamic(ExtendedProperties).['Number of failed authentication attempts to host'])
```

# Join versus Union

In this section we will walk through demonstrating how some of these commands work.  We'll first start by defining two tables within our query, that we can use to see how different commands interact with them.  When proceeding through this section, ensure that these two table definitions are at the beginning of your query.

Note:  Throughout this section the terms "line" and "record" are inter-changeable.

``` c
let Table1 = datatable(ID:int,Date:datetime,Text:string,Boolean:bool,object:dynamic)[
    1,"2021-01-01","Left table ID 1",true,"{'key':'value1'}",
    2,"2021-01-01","Left table ID 2",false,"{'key':'value2'}",
    3,"2021-02-15","Left table ID 3",true,"{'key':'value3'}",
    3,"2021-02-15","Left table ID 3 again",true,"{'key':'value3again'}",
    4,"2021-02-15","Left table ID 4",false,"{'key':'value4'}",
    5,"2021-02-15","Left table ID 5",true,"{'key':'value4'}"
];
let Table2 = datatable(Identifier:int, Date:datetime, Description:string, Boolean:bool)[
    1,"2021-01-01","Right table id 1",false,
    2,"2021-01-01","Right table id 2",false,
    3,"2021-02-15","Right table id 3",false,
    3,"2021-02-15","Right table id 3 again",true
];
```

## Join

`Table1 | join kind=innerunique Table2 on $left.ID == $right.Identifier`

Join combines records from different tables into a single record in a new table, based on a shared value.  How this is carried out depends on the kind of join.

By default "join" combines lines from the left (first) table with lines from the right (second) table, based on a shared value in a column within each table.  For example this might be a CorrelationID or UPN.  In our example the specified column is ID for the left table and Identifier for the right table.

All columns from both tables exist in the new table, and any columns that have the same name in both tables have a "1" added to the end of their name if they came from the right table.  In our example the left table's "Boolean" column retains its name, and the one from the right table is renamed "Boolean1"

Different kinds of joins produce different results.

|Kind|Result|
|-----|-----|
|**Innerunique**|Default behavior.  Only the first line containing any given value is returned from the left table. Any others are discarded (such as the second "ID:3" from the left table).  This first line from the left table is joined with all matching lines from the right table.  This is why in our example the first ID:3 from the left table appears twice (matches with two different records in the right table), but the second ID:3 doesn't appear at all.|
|**Inner**|Same as innerunique, but all lines with matching values in the left table are joined to their equivalents in the right table.  In our example this results in 6 lines, a single match on both sides for IDs 1 and 2, and four matches for ID:3 because there are two in the left table and two in the right (2x2=4).|
|**leftouter**|Same as an inner join, plus all non-matching records from the left table are returned (with empty values for any columns coming from the right table, of course)|
|**rightouter**|Opposite of a leftouter, so an inner plus all non-matching records from the right table.|
|**fullouter**|Same as inner, plus all non-matching records from both tables.|
|**leftanti**<br>(or anti, or leftantisemi)|Returns only **non-matching** records from the left table.|
|**rightanti**<br>(or rightantisemi)|Returns only **non-matching** records from the right table.|
|**leftsemi**|Returns all matching records from the left table, but **does not** join the columns from the matching records on the right table.|
|**rightsemi**|Returns all matching records from the right table, but **does not** join the columns from the matching records on the left table.|

To make it easier, you can think of the terms thusly:
- Inner:  Inside the overlap between the tables.
- Outer:  Inner plus anything outside the overlap between the tables.
- Anti:  Excludes anything inside the overlap between the tables. (An "anti-join", if you will.)
- Semi:  Half of the join.  Just the records in the overlap from the indicated side.

## Union

Union combines records from two or more tables into a single table.  Unlike **join**, it does not create combined records.

`Table1 | union withsource=SourceTable kind=outer Table2`

This query will produce 10 records, six from the first table and four from the second.

Union also has different kinds:

|Kind|Result|
|-----|-----|
|Outer|This is the default.  Returns all records, including all of their columns, from each table.
|Inner|Returns all of the records from each table, but only columns with the exact same names.  Any columns that don't exist in both tables are discarded.|

There is also an optional **withsource** argument that allows you to add a column that tells you which source table each record originally came from.

## 

# Appendix:  Data Types

|Type|Other Names|.NET Type|Kusto gettype() function|
|:---|:---|:---|:---|
|string||System.String|string|
|datetime|date|System.DateTime|datetime|
|int||system.Int32|int|
|long||System.Int64|long|
|real|double|System.Double|real|
|bool|boolean|System.Boolean|Int8|
|dynamic||System.Object|array or dictionary|
|guid|uniqueid, uuid|System.Guid|guid|
|timespan|time|System.TimeSpan|timespan|


# Appendix:  Example Queries

## Example Log Analytics Queries

The below sample queries serve to help users understand how KQL (Kusto Query Language) queries are constructed in Log Analytics to allow them to find the data they need.

|Source|Example Query or Queries|
|:---|:---|
|Azure Activity|<code>AzureActivity</code><br><code>&#124;where TimeGenerated < datetime(2019-10-09)</code><br><code>&#124;summarize by OperationName</code><br><code>&#124;sort by OperationName asc nulls last<br><br>AzureActivity</code><br><code>&#124;where OperationName == "Microsoft.Authorization/policies/deny/action"</code><br><code>&#124;where parse_json(Properties).isComplianceCheck == "True"</code><br><code>&#124;where parse_json(tostring(parse_json(Properties).policies))[0].policyDefinitionId endswith "policydefinitionName/"</code>|
|NSG Flow Logs|<code>AzureNetworkAnalytics_CL</code><br><code>&#124;summarize by ResourceType</code>|
|Network Interface Card|<code>NetworkMonitoring</code><br><code>&#124;limit 5</code>|
|VM Host|<code>Heartbeat</code><br><code>&#124;where OSType == 'Windows'</code><br><code>&#124;summarize arg_max(TimeGenerated, *) by SourceComputerId</code><br><code>&#124;top 500000 by Computer asc</code><br><code>&#124;render table</code>|
|Guest OS Performance Counters|<code>Perf</code><br><code>&#124;where CounterName == "Free Megabytes" and Computer == "Workstation"</code><br><code>&#124;where CounterValue < 40000 and InstanceName !startswith "HarddiskVolume"</code><br><code>&#124;where InstanceName != "_Total"</code><br><code>&#124;sort by TimeGenerated desc nulls last</code><br><code>&#124;extend Drive=InstanceName,Free=CounterValue</code><br><code>&#124;project Drive,Free,Computer</code>|
|Guest OS Security Logs|<code>search in (SecurityEvent) *</code><br><code>&#124;project TimeGenerated, Account, Activity, Computer</code><br><code>&#124;sort by TimeGenerated desc</code>|
|Guest OS Logs (Application, System, etc.)|<code>Event</code><br><code>&#124;where EventLog in ("Application", "System")</code><br><code>&#124;where EventLevelName == "error"</code><br><code>&#124;project TimeGenerated,Source,RenderedDescription</code>|
|Find Repeated Azure Policy Failures|<code>let PolicyName = "Deny-Storage-NoServiceEndpoints";</code><br><code>let Subscriptions = dynamic(["a1234567-8901-234b-56c7-d89e0f12a345"]);<br>let Exceptions = dynamic(["someexemptedresourcename"]);</code><br><code>AzureActivity</code><br><code>&#124; where TimeGenerated >= ago(2d)</code><br><code>&#124; where SubscriptionId in (Subscriptions)</code><br><code>&#124; where Resource !in (Exceptions)</code><br><code>&#124; project SubscriptionId, ResourceGroup, Resource, Category, Properties</code><br><code>&#124; where Category == "Policy"</code><br><code>&#124; where isnotempty(Properties)</code><br><code>&#124; extend Policy = todynamic(tostring(todynamic(Properties).policies))</code><br><code>&#124; mvexpand Policy</code><br><code>&#124; where Policy.policyDefinitionName == PolicyName</code><br><code>&#124; summarize Count = count() by SubscriptionId, ResourceGroup, Resource</code><br><code>&#124; where Count >= 2</code><br><code>&#124; project-away Count, SubscriptionId</code>|

## Example Application Insights Queries
Application Insights logs are also kept in a Log Analytics workspace, but this workspace is found within the Application Insights resource itself.

|Source|Example Query or Queries|
|:---|:---|
|App Insights - Traces|<code>traces &#10; &#13; </code><br><code>&#124;take 500</code>|
|App Insights – Availability/Ping Tests|<code>availabilityResults</code><br><code>&#124;limit 50</code><br><code>&#124;render scatterchart</code>|
|App Insights - Metrics|<code>performanceCounters</code><br><code>&#124;where category == "Process" and counter == "% Processor Time"</code><br><code>&#124;top-hitters 100 of instance<br><br>customMetrics</code><br><code>&#124;where name == "HeartbeatState"</code><br><code>&#124;where customDimensions.appSrv_SiteName == "someSiteName"</code>|
|App Insights - Performance|<code>requests</code><br><code>&#124;where id == "&#124;c5107f93643a9c4eb57193a05aa1e2ec.a9bc336_"</code><br><code>&#124;where timestamp >= ago(3d)</code>|
|App Insights - Failures|<code>exceptions</code><br><code>&#124;summarize count() by appId </code>|

# Appendix:  Cheat Sheet

|Action|Query|
|-----|-----|
|Search for a term in all tables|`search in (*) "term"`|
|Get Azure firewall records|`let rulesets = dynamic(["AzureFirewallApplicationRule","AzureFirewallNetworkRule"]);`<br>`AzureDiagnostics`<br>`\| where Category in (rulesets)`|
|Get Azure firewall records|<pre lang="kusto">let rulesets = dynamic(["AzureFirewallApplicationRule","AzureFirewallNetworkRule"]);<br>AzureDiagnostics<br>\| where Category in (rulesets)</pre>|
