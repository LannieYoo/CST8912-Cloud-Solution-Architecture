# Graded Lab Activity #11

**Azure Monitor: uptime checks, alert rules, a CPU chart on a dashboard, log queries, and monitoring of Azure Data Factory**

| | |
|---|---|
| **Name** | Hye Ran Yoo |
| **Student number** | 041145212 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Date** | December 8, 2026 |

## What this lab does

I monitored three resources in Canada Central with Azure Monitor: a virtual machine, a storage account and a Data Factory. The lab document has ten lines, and I use them as Task 1 to Task 10.

1. Uptime check (Task 1). I create the storage account `st8912lab11hry` and the virtual machine `vm-8912-lab11`, and I look at their availability metrics.
2. Alert policy (Task 2). The alert rule `VM is not available` sends an email when the VM Availability Metric is less than 1. I shut down the VM to test it.
3. CPU chart on a dashboard (Task 3). I pin the Percentage CPU chart of the VM to the shared dashboard `Lab11 Monitoring`.
4. Log queries (Task 4). The VM sends its logs to the Log Analytics workspace `law-8912-lab11`, and I run two queries.
5. Data Factory (Task 5). I create `adf8912lab11hry` and a small copy pipeline, so the Data Factory has runs to monitor.
6. Log Analytics workspace (Task 6). `law-8912-lab11` in Canada Central.
7. Diagnostic settings (Task 7). The setting `adf-to-law` sends the logs and metrics of the Data Factory to the workspace.
8. Log solution (Task 8). I review the Data Factory logs with two queries.
9. Alerts for Data Factory (Task 9). The alert rule `ADF pipeline failed` sends an email when a pipeline run fails. I made one run fail to test it.
10. Clean up (Task 10). I delete the resource group `cst8912-lab11`.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 34, "padding": 8, "wrappingWidth": 640}, "themeVariables": {"fontSize": "15px"}}}%%
flowchart TB
    subgraph TA["Tasks 1, 2, 3 · Metrics of the VM and the storage account"]
        direction LR
        A1["<b>VM vm-8912-lab11</b><br/>Standard_B2ats_v2, 1 GiB memory<br/><b>Storage account st8912lab11hry</b>"]
        A2["<b>Metrics</b><br/>VM Availability Metric, Availability<br/>Percentage CPU on the dashboard Lab11 Monitoring"]
        A3["<b>Alert rule VM is not available</b><br/>VM Availability Metric less than 1<br/>action group Lab11 operations team → email"]
        A1 ==> A2 ==> A3
    end
    subgraph TB2["Tasks 4, 6 · Logs of the VM"]
        direction LR
        B1["<b>VM → Monitor → Configure</b><br/>Log-based metrics<br/>data collection rule msvmi-canadacentral-vm-8912-lab11"]
        B2["<b>Log Analytics workspace law-8912-lab11</b><br/>queries on Heartbeat and InsightsMetrics"]
        B1 ==> B2
    end
    subgraph TC["Tasks 5, 7, 8, 9 · Monitoring of the Data Factory"]
        direction LR
        C1["<b>Data Factory adf8912lab11hry</b><br/>CopyPipeline_jpt<br/>input/datafile.csv → output/"]
        C2["<b>Diagnostic setting adf-to-law</b><br/>pipeline, activity and trigger runs logs<br/>AllMetrics"]
        C3["<b>Logs in law-8912-lab11</b><br/>queries on ADFPipelineRun<br/>and ADFActivityRun"]
        C4["<b>Alert rule ADF pipeline failed</b><br/>Failed pipeline runs greater than 0<br/>same action group → email"]
        C1 ==> C2 ==> C3
        C1 ==> C4
    end
    TD["<b>Task 10 · Clean up</b><br/>Delete resource group cst8912-lab11<br/>(16 resources)"]
    TA ==>|"alert email at 3:53 PM"| TB2
    TB2 ==>|"the same workspace"| TC
    TC ==>|"alert email at 4:17 PM"| TD
    classDef metric fill:#E3F0FC,stroke:#0078D4,stroke-width:2px,color:#0B2A4A
    classDef logs fill:#E5F6EC,stroke:#2B8A3E,stroke-width:2px,color:#0E3B1B
    classDef adf fill:#FFF4E5,stroke:#D9480F,stroke-width:2px,color:#4A1E00
    classDef outside fill:#FFFFFF,stroke:#555555,stroke-width:2px,color:#222222
    class A1,A2,A3 metric
    class B1,B2 logs
    class C1,C2,C3,C4 adf
    class TD outside
    style TA fill:#F7FBFF,stroke:#0078D4,stroke-dasharray:4 3,color:#0B2A4A
    style TB2 fill:#F6FCF8,stroke:#2B8A3E,stroke-dasharray:4 3,color:#0E3B1B
    style TC fill:#FFFBF5,stroke:#D9480F,stroke-dasharray:4 3,color:#4A1E00
```

The blue boxes are the metrics of the VM and the storage account, the green boxes are the logs of the VM and the orange boxes are the Data Factory. Everything is in the resource group `cst8912-lab11` in Canada Central.

**Where I set each part.**

| Task | Portal page | What I set |
|---|---|---|
| 1 | Storage accounts → Create, then Containers | `st8912lab11hry`, Standard, LRS, containers `input` and `output`, file `datafile.csv` |
| 1 | Virtual machines → Create | `vm-8912-lab11`, Ubuntu Server 24.04 LTS, size `Standard_B2ats_v2`, public inbound ports None |
| 1 | VM → Metrics, Storage account → Metrics | VM Availability Metric, Availability |
| 2 | VM → Alerts → Create → Alert rule | Rule `VM is not available`, action group `Lab11 operations team` with one email |
| 3 | VM → Metrics → Save to dashboard | Percentage CPU chart, shared dashboard `Lab11 Monitoring` |
| 4 | VM → Monitor → Configure, then Log Analytics workspace → Logs | Log-based metrics to `law-8912-lab11`, two queries |
| 5 | Data factories → Create, then Data Factory Studio → Copy Data tool | `adf8912lab11hry`, pipeline `CopyPipeline_jpt` |
| 6 | Log Analytics workspaces → Create | `law-8912-lab11`, Canada Central |
| 7 | Data Factory → Diagnostic settings | `adf-to-law`, three log categories and AllMetrics, Resource specific |
| 8 | Marketplace, then Data Factory → Logs | Queries on `ADFPipelineRun` and `ADFActivityRun` |
| 9 | Data Factory → Alerts → Create → Alert rule | Rule `ADF pipeline failed`, the same action group |
| 10 | Resource group → Delete resource group | `cst8912-lab11` with all the resources of this lab |

## Changes from the instructions

| Instruction | What I did | Why |
|---|---|---|
| The introduction: Cloud Monitoring, Compute Engine instance, Cloud Monitoring agent | Azure Monitor, an Azure virtual machine, the monitoring setup of the VM (Monitor → Configure) | The introduction uses Google Cloud names. The task list says "create resources for azure". |
| Line 1: "a virtual machine with lowest memory option" | Size `Standard_B2ats_v2` with 1 GiB memory | `Standard_B1ls` (0.5 GiB) and `Standard_B1s` (1 GiB) are not available for my subscription in Canada Central. 1 GiB was the lowest memory that I could select. |
| Line 1: "Create an uptime check" | The metric VM Availability Metric for the VM and the metric Availability for the storage account | Azure Monitor has no page named uptime check. These two metrics show if the resource is up. |
| Line 2: an alert when certain events happen | To test the rule I shut down the VM from inside with Run command | According to the Azure documentation, a VM that is stopped from the portal sends no value for this metric. A VM that is shut down from inside sends 0, so the rule can fire. |
| Line 5: "Create azure data factory" | I also created a small copy pipeline with the Copy Data tool (`input/datafile.csv` → `output/`) | Without a pipeline run the Data Factory has no logs, so lines 7, 8 and 9 would have nothing to show. |
| Line 6: the Log Analytics workspace is the sixth line | I created the workspace first | Lines 4 and 7 both send data to the workspace. In this report it is still Task 6. |
| Line 8: "Create and review a Log Solution" | I searched the Marketplace for "Azure Data Factory Analytics". It was not in the results. I reviewed the logs with queries in Data Factory → Logs | I could not find the solution in the Marketplace. The queries read the same Data Factory logs in the workspace. |
| Line 9: "Setup Monitor Alerts" | To test the rule I deleted the source file and ran the pipeline again | The rule needs a failed pipeline run. |

## Before Task 1. Check what my subscription can use

- Before the lab I checked the VM sizes of Canada Central in Cloud Shell with a read-only command.
- `Standard_B1ls` and `Standard_B1s` show NotAvailableForSubscription. The next sizes with 1 GiB memory have no restriction. I chose `Standard_B2ats_v2`.

![VM sizes with the lowest memory in Canada Central](screenshots/00-precheck-vm-sizes.png)

## Task 1. Create an uptime check for the storage account and the virtual machine

**The storage account. Storage accounts → Create.**

| Setting | Value |
|---|---|
| Resource group | `cst8912-lab11` |
| Storage account name | `st8912lab11hry` |
| Region | Canada Central |
| Primary service | Azure Blob Storage or Azure Data Lake Storage |
| Performance | Standard |
| Redundancy | Locally redundant storage (LRS) |

![Create a storage account, Basics](screenshots/01a-storage-basics.png)

![Create a storage account, Review + create](screenshots/01a2-storage-review.png)

- The deployment finished at 2:42 PM.

![Storage account deployment complete](screenshots/01b-storage-created.png)

**Two containers and one file.**
- I created the containers `input` and `output`. I uploaded `datafile.csv` (60 B) to `input`. The Data Factory pipeline of Task 5 copies this file.

![Containers input and output](screenshots/01c-containers.png)

![datafile.csv in the container input](screenshots/01d-input-datafile.png)

**The virtual machine. Virtual machines → Create.**

| Setting | Value |
|---|---|
| Resource group | `cst8912-lab11` |
| Virtual machine name | `vm-8912-lab11` |
| Region | Canada Central |
| Image | Ubuntu Server 24.04 LTS, x64 Gen2 |
| Size | `Standard_B2ats_v2`, 2 vCPUs, 1 GiB memory |
| Authentication type | SSH public key |
| Public inbound ports | None |

![Create a virtual machine, Basics, name, region and image](screenshots/01e-vm-basics-1.png)

![Create a virtual machine, Basics, size and inbound ports](screenshots/01e2-vm-basics-2.png)

- I do not connect to the VM in this lab, so no inbound port is open.
- The deployment is complete. It started at 2:52 PM.

![Virtual machine deployment complete](screenshots/01h-vm-created.png)

**Uptime check of the virtual machine. VM → Metrics → VM Availability Metric.**
- The value is 1 when the VM is running. The line stayed at 1 for the last 30 minutes.

![VM Availability Metric of vm-8912-lab11](screenshots/01i-vm-availability.png)

**Uptime check of the storage account. Storage account → Metrics → Availability.**
- Availability is the percentage of successful requests. It was 100%.

![Availability of st8912lab11hry](screenshots/01j-storage-availability.png)

## Task 2. Define an alert policy

**The condition. VM → Alerts → Create → Alert rule.**

| Setting | Value |
|---|---|
| Signal name | VM Availability Metric (Preview) |
| Aggregation type | Average |
| Value is | Less than |
| Threshold | 1 |
| Check every | 1 minute |
| Lookback period | 5 minutes |

![Create an alert rule, Condition](screenshots/02a-alert-vm-condition.png)

**The action group. Actions → Use action groups → Create action group.**
- Action group name `Lab11 operations team`, display name `Lab11Ops`, region Global.

![Create action group, Basics](screenshots/02b-action-group-basics.png)

- One notification: type Email/SMS message/Push/Voice, name `email-ops`, Email with my Algonquin address.

![Create action group, Notifications](screenshots/02c-action-group-notifications.png)

![Create action group, Review + create](screenshots/02c2-action-group-review.png)

- The alert rule now uses this action group.

![Create an alert rule, Actions](screenshots/02c3-alert-vm-actions.png)

**The details. Severity 3 - Informational, alert rule name `VM is not available`.**

![Create an alert rule, Details](screenshots/02d-alert-vm-details.png)

**Review + create → Create.**
- The price of the rule is 0.10 USD per month.

![Create an alert rule, Review + create](screenshots/02e-alert-vm-review.png)

- The rule is Enabled.

![Alert rules of the VM](screenshots/02f-alert-rules-list.png)

- At 3:38 PM I received the email that says my address is in the action group.

![Email: added to the action group](screenshots/02c4-action-group-email.png)

**Test: shut down the VM from inside. VM → Run command → RunShellScript.**
- The script is `sudo shutdown -h +1`. The output says the shutdown is scheduled for 20:50 UTC (3:50 PM).

![Run command with the shutdown script](screenshots/02h-run-command-shutdown.png)

- The alert fired at 3:53 PM.

![Alerts of the VM, one fired alert](screenshots/02j-alerts-fired.png)

- The alert details say that the average VM Availability Metric crossed the threshold of 1 and reached 833.33m (0.83).

![Alert details](screenshots/02k-alert-details.png)

- The email "Azure: Activated Severity: 3 VM is not available" arrived at 3:53 PM. The value in the email is 0.833333.

![The alert email](screenshots/02i-alert-email-fired.png)

## Task 3. Create a chart with the CPU metrics of the instance on a dashboard

**The chart. VM → Metrics → Percentage CPU, Avg.**
- The average of the last hour was about 1.1%. The peak at about 3:00 PM was about 7%.

![Percentage CPU chart of vm-8912-lab11](screenshots/03a-vm-cpu-chart.png)

**Save to dashboard → Pin to dashboard → Create new.**
- Type Shared, dashboard name `Lab11 Monitoring`, resource group `cst8912-lab11`.
- A shared dashboard is a resource in the resource group, so it is deleted with the resource group in Task 10.

![Pin to dashboard](screenshots/03b-pin-to-dashboard.png)

![Notification: pinned to the new shared dashboard](screenshots/03b2-dashboard-pinned-notification.png)

**The dashboard `Lab11 Monitoring`.**
- The dashboard shows the chart "Avg Percentage CPU for vm-8912-lab11".

![Dashboard Lab11 Monitoring with the CPU chart](screenshots/03c-dashboard-cpu-chart.png)

## Task 4. Use log queries to interact with data

**Send the logs of the VM to the workspace. VM → Monitor → Configure.**
- I selected "[Classic] Log-based metrics" with the Log Analytics workspace `law-8912-lab11` (Task 6). The portal made the data collection rule `msvmi-canadacentral-vm-8912-lab11`.
- I did not enable the recommended alerts. The alert of this lab is the rule of Task 2.

![Configure monitor, Capabilities](screenshots/04a-vm-monitor-configure.png)

![Configure monitor, Review + enable](screenshots/04a2-vm-monitor-review.png)

**The charts made from the logs. VM → Monitor.**
- CPU Utilization was about 0.45% on average. Available Memory was about 485 MB.

![CPU Utilization chart](screenshots/04b-vm-insights-cpu.png)

![Available Memory chart](screenshots/04b2-vm-insights-memory.png)

**Query 1. Log Analytics workspace → Logs.**
- The query counts the heartbeat records of each computer. The result is one computer, `vm-8912-lab11`, with 30 records.

```
Heartbeat
| summarize count() by Computer
```

![Query on Heartbeat](screenshots/04c-query-heartbeat.png)

**Query 2. The CPU of the last hour as a time chart.**
- The query takes the CPU records, makes the average of every 5 minutes and draws a chart. The result has 6 records between 0.44% and 0.47%.

```
InsightsMetrics
| where TimeGenerated > ago(1h)
| where Name == "UtilizationPercentage"
| summarize avg(Val) by bin(TimeGenerated, 5m), Computer
| render timechart
```

![Query on InsightsMetrics with a time chart](screenshots/04d-query-cpu-timechart.png)

## Task 5. Create Azure Data Factory in Canada Central

**Data factories → Create.**

| Setting | Value |
|---|---|
| Resource group | `cst8912-lab11` |
| Name | `adf8912lab11hry` |
| Region | Canada Central |
| Version | V2 |
| Git configuration | Configure Git later |

![Create Data Factory, Basics](screenshots/05a-adf-basics.png)

- The deployment is complete. It started at 3:01 PM.

![Data Factory deployment complete](screenshots/05b-adf-created.png)

**A copy pipeline for the logs. Data Factory Studio → Ingest → Copy Data tool.**
- I set the diagnostic setting of Task 7 before this step, so the first run is already in the logs.
- Built-in copy task, Run once now.
- Source: connection `AzureBlobStorage1` to `st8912lab11hry`, file `input/datafile.csv`, Binary copy.

![Copy Data tool, Source](screenshots/05c1-adf-source.png)

- Destination: the same connection, folder path `output/`.

![Copy Data tool, Destination](screenshots/05c2-adf-destination.png)

- The task name is `CopyPipeline_jpt`.

![Copy Data tool, Summary](screenshots/05c-adf-copy-summary.png)

![Copy Data tool, Deployment complete](screenshots/05c3-adf-deployment-complete.png)

- The pipeline run started at 3:13:35 PM and ended at 3:14:02 PM. The status is Succeeded and the duration is 27 seconds.

![Pipeline runs, one succeeded run](screenshots/05d-adf-pipeline-succeeded.png)

- The file `datafile.csv` is in the container `output`.

![datafile.csv in the container output](screenshots/05e-output-datafile.png)

## Task 6. Create Azure Log Analytics workspace in the same region

**Log Analytics workspaces → Create.**
- Resource group `cst8912-lab11` (new), name `law-8912-lab11`, region Canada Central. This is the region of all the other resources.
- I created the workspace on December 7, before the other resources.

![Create Log Analytics workspace, Basics](screenshots/06a-law-basics.png)

![Log Analytics workspace deployment complete](screenshots/06b-law-created.png)

- The location is Canada Central. The pricing tier is Pay-as-you-go.

![Log Analytics workspace overview](screenshots/06c-law-overview.png)

## Task 7. Configure Diagnostic settings for Azure Data Factory

**Data Factory → Diagnostic settings → Add diagnostic setting.**

| Setting | Value |
|---|---|
| Diagnostic setting name | `adf-to-law` |
| Logs | Pipeline activity runs log, Pipeline runs log, Trigger runs log |
| Metrics | AllMetrics |
| Destination | Send to Log Analytics workspace, `law-8912-lab11` |
| Destination table | Resource specific |

- With "Resource specific" the logs go to their own tables, for example `ADFPipelineRun` and `ADFActivityRun`.

![Diagnostic setting adf-to-law](screenshots/07a-adf-diagnostic-setting.png)

- In the resource group, the diagnostics status of `adf8912lab11hry` is Enabled.

![Diagnostic settings of the resource group](screenshots/07b-diag-settings-enabled.png)

## Task 8. Create and review a Log Solution for the Azure Data Factory

**Search for the solution in the Marketplace.**
- I searched for "Azure Data Factory Analytics". There were 338 results, but none of them had this name. So I reviewed the logs with queries.

![Marketplace search for Azure Data Factory Analytics](screenshots/08a-marketplace-search.png)

**Review the pipeline runs. Data Factory → Logs.**
- The run of Task 5 has three records: Queued, InProgress and Succeeded. The times are in UTC, so 8:14 PM is 3:14 PM in Ottawa.

```
ADFPipelineRun
| project TimeGenerated, PipelineName, Status, RunId
| order by TimeGenerated desc
```

![Query on ADFPipelineRun](screenshots/08c-query-adf-pipeline-run.png)

**Review the activity runs.**
- The pipeline has one activity, `Copy_jpt`, of the type Copy. It also has the records Queued, InProgress and Succeeded.

```
ADFActivityRun
| project TimeGenerated, PipelineName, ActivityName, ActivityType, Status
| order by TimeGenerated desc
```

![Query on ADFActivityRun](screenshots/08d-query-adf-activity-run.png)

## Task 9. Set up Monitor Alerts for Azure Data Factory

**The condition. Data Factory → Alerts → Create → Alert rule.**

| Setting | Value |
|---|---|
| Signal name | Failed pipeline runs metrics |
| Aggregation type | Total |
| Value is | Greater than |
| Threshold | 0 |
| Check every | 1 minute |
| Lookback period | 5 minutes |

![Create an alert rule, Condition](screenshots/09a-alert-adf-condition.png)

**The action group. Actions → Use action groups → Select action groups.**
- I selected the action group of Task 2, `Lab11 operations team`.

![Select action groups](screenshots/09b0-alert-adf-select-action-group.png)

**Review + create → Create.**
- Alert rule name `ADF pipeline failed`, severity 3 - Informational.

![Create an alert rule, Review + create](screenshots/09d-alert-adf-review.png)

- The rule is Enabled.

![Alert rules of the Data Factory](screenshots/09e-alert-adf-rules-list.png)

**Test: make a pipeline run fail.**
- I deleted `datafile.csv` from the container `input`. The container is empty.

![The container input is empty](screenshots/09f-input-empty.png)

- I ran the pipeline again with Trigger now. The run started at 4:11:57 PM and ended at 4:12:18 PM. The status is Failed, because the source file was not in the container.

![Pipeline runs, one failed and one succeeded](screenshots/09g-adf-pipeline-failed.png)

- The log query of Task 8 shows the failed run too.

![Query on ADFPipelineRun with the failed run](screenshots/08e-query-adf-pipeline-run-failed.png)

- The email "Azure: Activated Severity: 3 ADF pipeline failed" arrived at 4:17 PM. The metric is PipelineFailedRuns and the value is 1.

![The alert email](screenshots/09h-alert-adf-email-fired.png)

- The alert fired at 4:15 PM. When I opened the Alerts page, the alert condition was already Resolved.

![Alerts of the Data Factory](screenshots/09i-alerts-adf-list.png)

![Alert details](screenshots/09j-alert-adf-details.png)

- My inbox has the emails of both rules: the VM alert at 15:53, the Data Factory alert at 16:17 and the email that this alert is resolved at 16:23.

![The alert emails in the inbox](screenshots/09h3-inbox-alert-emails.png)

## Task 10. Delete all the resources

**The resources before the delete.**
- The resource group has the VM with its disk, network interface, public IP address, network security group, SSH key and virtual network, the storage account, the Data Factory, the Log Analytics workspace, the data collection rule, the two alert rules, the action group and the shared dashboard.

![Resources in the resource group](screenshots/10a-rg-resources-before-delete.png)

**Resource group `cst8912-lab11` → Delete resource group.**
- The overview above lists 15 resources. The confirmation page says that 16 resources are deleted, because it also counts hidden types. I typed the name and clicked Delete.

![Delete a resource group](screenshots/10b-rg-delete-confirm.png)

- After the delete, only `NetworkWatcherRG` is left in the subscription.

![Resource groups after the delete](screenshots/10c-rg-deleted.png)

## What I learned

- Azure Monitor has two kinds of data. Metrics are numbers that I can see in a chart right away, for example VM Availability Metric and Percentage CPU. Logs go to a Log Analytics workspace and I read them with queries.
- A storage account and a VM give their metrics without any setup. For the logs I had to turn something on: Monitor → Configure for the VM and a diagnostic setting for the Data Factory.
- The VM Availability Metric is 1 when the VM runs. After the shutdown the 5-minute average went down to 0.83, and the alert fired about 3 minutes after the shutdown time.
- An alert rule has three parts: the scope (the resource), the condition (the metric and the threshold) and the action group (who gets the message). I used one action group for both rules.
- The alert of the Data Factory resolved by itself about 7 minutes after it fired, and I received a second email for that.
- The times are not shown in the same way everywhere. The portal pages show local time, but the log queries of the Data Factory and the alert emails show UTC.
- The diagnostic setting only sends the runs that happen after I save it. So I set it before the first pipeline run.
- The solution "Azure Data Factory Analytics" was not in the Marketplace. With the destination table "Resource specific" I could read the same logs in the tables `ADFPipelineRun` and `ADFActivityRun`.
