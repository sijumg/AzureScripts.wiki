# Kusto Queries
## Gather Log Workspace Usage
```
Usage
//| where TimeGenerated > startofday(ago(20d))
| where TimeGenerated between(datetime("2022-03-05 00:00:42") .. datetime("2022-03-21 00:00:27"))
| where IsBillable == true
| summarize IngestedGB = sum(Quantity) / 1000 by  DataType
| sort by IngestedGB desc
| render piechart
```
## Find performance data by counter
```
find where TimeGenerated > ago(30d) project _BilledSize, _IsBillable, Computer, Type , CounterName| where _IsBillable == true and Type != "Usage"
| extend computerName = tolower(tostring(split(Computer, '.')[0])) | summarize BillableDataBytes = sum(_BilledSize) by CounterName| sort by BillableDataBytes desc nulls last
//| where CounterName == "% Processor Time"
```