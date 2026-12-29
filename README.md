# Windows Server health checks

![Project logo](./logo.png)

I wrote these two PowerShell scripts in September 2019 to answer two questions. Which volumes are running out of space? How much memory would the VMs on each Hyper-V host need to start?

This archive keeps the original scripts. The examples below use invented data. I haven't retested the scripts on current Windows Server releases.

## Disk space by server

[FreeSpaceOnDisksOnServers.ps1](./FreeSpaceOnDisksOnServers.ps1) reads `servers.txt` from the script directory. Put one hostname or fully qualified domain name on each line. The script skips any line containing `#`. Leave out blank lines.

```text
# Lab machines
files-01.example.invalid
files-02.example.invalid
```

The script uses Windows PowerShell's [Get-WmiObject](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-wmiobject?view=powershell-5.1). It needs name resolution, ICMP and permission to query remote WMI with the current account. The sample names above are placeholders.

It pings each server, then queries fixed logical disks (`Win32_LogicalDisk`, drive type 3) when it gets an address. Each disk gets a console entry and a row in `yyyy-MM-dd--HH-mmServerDiskSpace.csv`.

```csv
Server,IPAddress,Drive,Freespace,Size,CopyPate,FreeSpaceInPercent
files-01.example.invalid,192.0.2.10,C:,25.00 GB,100.00 GB,25.00 GB/100.00 GB,25.00%
```

`CopyPate` is the original column name. An `NA` row means the script couldn't report a disk. Check connectivity and WMI permissions before concluding the server is down. The script checks the ping address without checking the reply status.

## Memory by Hyper-V host and VM

[ClusterHyperVVmCheck.ps1](./ClusterHyperVVmCheck.ps1) starts with [Get-Cluster](https://learn.microsoft.com/en-us/powershell/module/failoverclusters/get-cluster) on the local cluster. It needs the FailoverClusters and Hyper-V PowerShell modules and read access to each node and its VMs. It discovers the nodes itself.

The console shows totals per host. The script writes VM details to `yyyy-MM-dd--HH-mm ClusterState.csv`, then appends host summaries using the same columns. Here are selected columns from one synthetic VM row.

```csv
name,host,State,CPU,memoryStartup,memoryMaximum,dynamicMemoryEnabled,memoryAssigned,memoryDemand
app-01,hv-01,Running,2,4 GB,16 GB,True,6 GB,5 GB
```

For startup capacity, the script adds dynamic VM startup memory to static VM memory. Its separate overcommit warning compares only dynamic VM maxima with total host capacity. It leaves out static VMs and host overhead. The static VM rows also report zero demand and can show a stale startup value. Check the original VM settings before making capacity decisions.

## Handling the reports

Both scripts write beside the script file. Use a private, writable directory and only query systems you administer. The scripts label binary GiB values as GB. Number formatting depends on the Windows locale.

Keep `servers.txt` and the CSVs out of version control. They can identify hosts, IP addresses, VMs, storage paths and snapshots.
