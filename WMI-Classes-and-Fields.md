On this page, I've collected some configuration information about available WMI classes and measures.  The list is not intended to document all available metrics, but rather to share some of the measures that we use at WorkWave.

Comments and suggestions welcome.

# General Measures
The following table lists measures that are applicable for any general server.

PerfMeter | Class | Path | Notes
:--- | :--- | :--- | :---

# IIS Measures
This table shows metrics that are generally useful for IIS.

PerfMeter | Class | Path | Notes
:--- | :--- | :--- | :---
Web Service(_Total)\Bytes Received/sec | | |
Web Service(_Total)\Bytes Sent/sec | | |
Web Service(_Total)\Current Connections | | |

# ASP Measures
PerfMeter | Class | Path | Notes
:--- | :--- | :--- | :---
Active Server Pages\Errors/Sec |||
Active Server Pages\Requests Executing |||
Active Server Pages\Requests Queued |||
Active Server Pages\Requests/Sec |||
Active Server Pages\Sessions Current |||

# MSSQL Measures

PerfMeter | Class | Path | Notes
:--- | :--- | :--- | :---
SQLServer:General Statistics\Active Temp Tables|||
SQLServer:Databases(_Total)\Active Transactions|||
SQLServer:SQL Errors(_Total)\Errors/sec|||
SQLServer:General Statistics\Logical Connections|||
SQLServer:General Statistics\Mars Deadlocks|||
SQLServer:Wait Statistics(Average wait time(ms))\LockWaits|||
SQLServer:SQL Statistics\Batch Requests/sec|||
SQLServer:Plan Cache(_Total)\Cache Hit Ratio|||
SQLServer:Memory Manager\Memory Grants Pending|||
SQLServer:Buffer Manager\Page life expectancy|||
