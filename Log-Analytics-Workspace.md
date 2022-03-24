# Kusto Queries
## Query to father Log Workspace Usage
```
Usage
//| where TimeGenerated > startofday(ago(20d))
| where TimeGenerated between(datetime("2022-03-05 00:00:42") .. datetime("2022-03-21 00:00:27"))
| where IsBillable == true
| summarize IngestedGB = sum(Quantity) / 1000 by  DataType
| sort by IngestedGB desc
| render piechart
```