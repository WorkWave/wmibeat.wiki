On this page, I've collected some configuration information about available WMI classes and measures.  The list is not intended to document all available metrics, but rather to share some of the measures that we use at WorkWave.

Comments and suggestions welcome.

# General Measures
The following table lists measures that are applicable for any general server.

PerfMeter | Class | Path | Notes
:--- | :--- | :--- | :---
System\Processes|||
System\Threads|||
Memory\% Committed Bytes In Use|||
Processor(_Total)\% Processor Time|||
Processor(_Total)\% Interrupt Time|||
Paging File(_Total)\% Usage|||
PhysicalDisk(_Total)\% Disk Read Time|||
PhysicalDisk(_Total)\% Disk Write Time|||
PhysicalDisk(_Total)\% Disk Time|||
LogicalDisk(_Total)\% Free Space|||


# IIS Measures
This table shows metrics that are generally useful for IIS.

PerfMeter | Class | Path | Notes
:--- | :--- | :--- | :---
Web Service(_Total)\Bytes Received/sec | | |
Web Service(_Total)\Bytes Sent/sec | | |
Web Service(_Total)\Current Connections | | |

## Test Table
<table>
<tr><th colspan="2" align="left">Class/Path</th><th>PerfMeter</th><th>Notes</th></tr>
<tr><td colspan="2">Win32_PerfFormattedData_ASP_ActiveServerPages<br/>Win32_PerfFormattedData_ASP_ActiveServerPages</td></tr>
<tr><td style="margin-left:15px">ErrorsDuringScriptRuntime</td><td></td><td></td></tr>
</table>

# ASP Measures
PerfMeter | Class | Path | Notes
:--- | :--- | :--- | :---
||Win32_PerfFormattedData_ASP_ActiveServerPages<br/>Win32_PerfRawData_ASP_ActiveServerPages|ErrorsDuringScriptRuntime|
||Win32_PerfFormattedData_ASP_ActiveServerPages<br/>Win32_PerfRawData_ASP_ActiveServerPages|ErrorsFromASPPreprocessor|
||Win32_PerfFormattedData_ASP_ActiveServerPages<br/>Win32_PerfRawData_ASP_ActiveServerPages|ErrorsFromScriptCompilers|
Active Server Pages\Errors/Sec |Win32_PerfFormattedData_ASP_ActiveServerPages<br/>Win32_PerfRawData_ASP_ActiveServerPages|ErrorsPerSec|
Active Server Pages\Requests Executing |Win32_PerfFormattedData_ASP_ActiveServerPages<br/>Win32_PerfRawData_ASP_ActiveServerPages|RequestsExecuting|
Active Server Pages\Requests Queued |Win32_PerfFormattedData_ASP_ActiveServerPages<br/>Win32_PerfRawData_ASP_ActiveServerPages|RequestsQueued|
Active Server Pages\Requests/Sec |Win32_PerfFormattedData_ASP_ActiveServerPages||
Active Server Pages\Sessions Current |Win32_PerfFormattedData_ASP_ActiveServerPages<br/>Win32_PerfRawData_ASP_ActiveServerPages|SessionsCurrent|

# MSSQL Measures

PerfMeter | Class | Path | Notes
:--- | :--- | :--- | :---
Process(sqlservr)\% Processor Time|||
SQLServer:Buffer Manager\Page life expectancy|||
SQLServer:Databases(_Total)\Active Transactions|||
SQLServer:General Statistics\Active Temp Tables|Win32_PerfFormattedData_MSSQLSERVER_SQLServerGeneralStatistics|ActiveTempTables|
SQLServer:General Statistics\Logical Connections|Win32_PerfFormattedData_MSSQLSERVER_SQLServerGeneralStatistics|LogicalConnections|
SQLServer:General Statistics\Mars Deadlocks|Win32_PerfFormattedData_MSSQLSERVER_SQLServerGeneralStatistics|MarsDeadlocks|
SQLServer:General Statistics\Processes blocked|Win32_PerfFormattedData_MSSQLSERVER_SQLServerGeneralStatistics|Processesblocked|
SQLServer:General Statistics\Transactions|Win32_PerfFormattedData_MSSQLSERVER_SQLServerGeneralStatistics|Transactions|
SQLServer:SQL Errors(_Total)\Errors/sec|||
SQLServer:Wait Statistics(Average wait time(ms))\LockWaits|||
SQLServer:SQL Statistics\Batch Requests/sec|||
SQLServer:Plan Cache(_Total)\Cache Hit Ratio|||
SQLServer:Memory Manager\Memory Grants Pending|||
SQLServer:Memory Manager\Target Server Memory (KB)|||

