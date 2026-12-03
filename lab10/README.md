# Graded Lab Activity #10

**Azure Logic Apps: alert emails from a SQL Database, an alert for a missing daily file, and monitoring**

| | |
|---|---|
| **Name** | Hye Ran Yoo |
| **Student number** | 041145212 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Date** | December 2, 2026 |

## What this lab does

I built two workflows with Azure Logic Apps (Consumption plan) and then I looked at how to monitor them. I did not write code. I picked a trigger and actions in the designer.

1. Query SQL Database and send alert emails (Task 1). I create the Logic App `la-8912-sql-alert` and the database `db8912` in Canada Central. The table `Alerts` has three rows. Every 3 minutes the workflow reads the rows and sends one email for each row.
2. Trigger an email when the daily file is missing (Task 2). I create the storage account `st8912lab10hry` with the container `dailyfiles`. The Logic App `la-8912-daily-file` runs every day at 6:00 PM. It lists the blobs in the folder of today, and it sends the email "Daily File Missing Alert" when the list fails.
3. Monitor workflows using Azure Monitor (Task 3). I look at the run history (status, duration, inputs and outputs of each step). I send the logs of the first Logic App to a Log Analytics workspace and to the storage account, and I query the logs.
4. Clean up (Task 4). I delete the resource group `cst8912-lab10`.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 34, "padding": 8, "wrappingWidth": 480}, "themeVariables": {"fontSize": "15px"}}}%%
flowchart TB
    subgraph T1["Task 1 · Query SQL Database and send alert emails"]
        direction LR
        A1["<b>Azure SQL Database db8912</b><br/>server sql8912lab10hry<br/>table Alerts with 3 rows"]
        A2["<b>Logic App la-8912-sql-alert</b><br/>Recurrence every 3 minutes<br/>Get rows (V2) → For each → Send an email (V2)"]
        A3["<b>Outlook inbox</b><br/>3 emails<br/>demoApp1, demoApp2, demoApp3"]
        A1 ==> A2 ==> A3
    end
    subgraph T2["Task 2 · Trigger an email when the daily file is missing"]
        direction LR
        B1["<b>Storage account st8912lab10hry</b><br/>container dailyfiles<br/>folder 2026/12/02"]
        B2["<b>Logic App la-8912-daily-file</b><br/>Recurrence every day at 6:00 PM<br/>Lists blobs (V2) → has failed → Send an email (V2)"]
        B3["<b>Outlook inbox</b><br/>no file: Daily File Missing Alert<br/>file uploaded: no email"]
        B1 ==> B2 ==> B3
    end
    subgraph T3["Task 3 · Monitor workflows using Azure Monitor"]
        direction LR
        C1["<b>Run history</b><br/>status, duration,<br/>inputs and outputs of each step"]
        C2["<b>Diagnostic setting diag-la-sql-alert</b><br/>Workflow runtime diagnostic events"]
        C3["<b>Log Analytics workspace law-8912-lab10</b><br/>query AzureDiagnostics, 28 rows"]
        C4["<b>Storage account st8912lab10hry</b><br/>container insights-logs-workflowruntime"]
        C2 ==> C3
        C2 ==> C4
    end
    T4["<b>Task 4 · Clean up</b><br/>Delete resource group cst8912-lab10<br/>(2 Logic Apps, 3 API connections, SQL server, 2 databases,<br/>storage account, Log Analytics workspace)"]
    T1 ==>|"3 emails at 5:37 PM"| T2
    T2 ==>|"alert at 6:12 PM, no alert at 6:18 PM"| T3
    T3 ==>|"logs of the runs at 6:25 PM"| T4
    classDef sql fill:#E3F0FC,stroke:#0078D4,stroke-width:2px,color:#0B2A4A
    classDef blob fill:#E5F6EC,stroke:#2B8A3E,stroke-width:2px,color:#0E3B1B
    classDef monitor fill:#FFF4E5,stroke:#D9480F,stroke-width:2px,color:#4A1E00
    classDef outside fill:#FFFFFF,stroke:#555555,stroke-width:2px,color:#222222
    class A1,A2,A3 sql
    class B1,B2,B3 blob
    class C1,C2,C3,C4 monitor
    class T4 outside
    style T1 fill:#F7FBFF,stroke:#0078D4,stroke-dasharray:4 3,color:#0B2A4A
    style T2 fill:#F6FCF8,stroke:#2B8A3E,stroke-dasharray:4 3,color:#0E3B1B
    style T3 fill:#FFFBF5,stroke:#D9480F,stroke-dasharray:4 3,color:#4A1E00
```

The blue boxes are Task 1, the green boxes are Task 2 and the orange boxes are Task 3. Everything is in the resource group `cst8912-lab10` in Canada Central.

**Where I set each part.**

| Task | Portal page | What I set |
|---|---|---|
| 1 | Logic apps → Add → Consumption, Multi-tenant | Resource group `cst8912-lab10` (new), name `la-8912-sql-alert`, Canada Central, Stateful |
| 1 | Azure SQL → SQL databases → Create | Database `db8912`, new server `sql8912lab10hry`, SQL authentication, Development, locally-redundant backup, public endpoint with both firewall options Yes, blank database |
| 1 | SQL database → Query editor | CREATE TABLE `Alerts`, three INSERT, SELECT |
| 1 | Logic app → Logic app designer | Recurrence 3 minutes → Get rows (V2) → For each `value` → Send an email (V2) |
| 2 | Storage accounts → Create, then Containers | `st8912lab10hry`, Standard, LRS, container `dailyfiles` |
| 2 | Logic app `la-8912-daily-file` → Logic app designer | Recurrence every day at 18:00 → Lists blobs (V2) with the folder expression → Send an email (V2), run after "has failed" |
| 3 | Logic app → Run history, Diagnostic settings. Log Analytics workspace → Logs | Run details, diagnostic setting `diag-la-sql-alert` to `law-8912-lab10` and `st8912lab10hry`, log query |
| 4 | Resource group → Delete resource group | `cst8912-lab10` with all the resources of this lab |

## Changes from the instructions

| Instruction | What I did | Why |
|---|---|---|
| Task 1, step 1: an Azure SQL Database instance | Workload environment Development. The default was Production | With Production the compute was Hyperscale with 2 vCores and a HA replica (about 640 USD per month). With Development it became General Purpose – Serverless, 1 vCore. |
| Task 1, step 2: "Query Editor (Preview)" | The new Query editor, SQL authentication | The portal has a new Query editor. The old one is now "Classic experience (preview)". |
| Task 1, step 3: `'youremail'` | My Algonquin email address | The emails are sent to this address. |
| Task 1, step 5: "SQL Server → Get rows" | SQL Server → Get rows (V2) | The action list of SQL Server only shows "Get rows (V2)". |
| Task 2, step 2: a folder named `yyyy-mm-dd`, for example `2025-11-27` | The workflow uses the folders year / month / day (`2026/12/02`). I also uploaded the file to a folder named `2026-12-02` | The goal of Task 2, the example path `/2025/11/27/datafile.csv` and the expression in step 4 all use year / month / day folders. The expression does not look in a folder named `2026-12-02`. |
| Task 2, step 3: every day at 6:00 PM | Interval 1, Frequency Day, Time zone Eastern Time, At these hours 18, At these minutes 0. I tested with Run | I finished the workflow at 6:10 PM, after the time of that day, so I started the two test runs with the Run button. |
| Task 2, step 4: `concat('/', utcNow('yyyy/MM/dd'))` | `concat('/dailyfiles/', utcNow('yyyy/MM/dd'))` | The folder path of Lists blobs (V2) starts with the container name. The run shows `/dailyfiles/2026/12/02`. The expression in the instructions has no container name. |
| Task 3: "Monitoring → Runs history" | Development Tools → Run history, and the Run history tab on the Overview page | In my portal Run history is under Development Tools. |
| Task 3: `where ResourceType == "WORKFLOWS"` | `where ResourceType startswith "WORKFLOWS"` | The query from the instructions returned no results. The values in my logs are `WORKFLOWS/RUNS`, `WORKFLOWS/RUNS/TRIGGERS` and `WORKFLOWS/RUNS/ACTIONS`. |

## Before Task 1. Check what my subscription can use

- Before the lab I checked with read-only commands that Logic Apps, Azure SQL Database (serverless, 1 vCore) and storage accounts are available in Canada Central, and that the names `sql8912lab10hry` and `st8912lab10hry` were free.
- The resource provider `Microsoft.Logic` was not registered in my subscription. I registered it in Cloud Shell with `az provider register -n Microsoft.Logic`.

## Task 1. Query SQL Database and send alert emails

**1. Provision required resources: the Logic App. Logic apps → Add → Consumption, Multi-tenant.**
- Consumption is pay-per-operation.

![Create Logic App, hosting plan](screenshots/01a-logicapp-plan.png)

| Setting | Value |
|---|---|
| Subscription | Azure for Students |
| Resource group | `cst8912-lab10` (new) |
| Logic App name | `la-8912-sql-alert` |
| Region | Canada Central |
| Enable log analytics | No (I use a diagnostic setting in Task 3) |
| Workflow Type | Stateful |

![Create Logic App, Basics](screenshots/01b-logicapp-basics.png)

![Create Logic App, Review + create](screenshots/01b2-logicapp-review.png)

- The deployment finished at 5:01 PM.

![Logic App deployment complete](screenshots/01c-logicapp-created.png)

**Check the email connection first. Logic app designer → Send an email (V2) → Sign in.**
- I tested the Office 365 Outlook connection before I created the database, because the email is the last step of both workflows.
- I signed in with my Algonquin account. The fields To, Subject and Body appeared, so the connection works. I discarded this test workflow.

![Office 365 Outlook connection](screenshots/02b-o365-connection-create.png)

![Send an email (V2) after the sign in](screenshots/02c-email-connection-ok.png)

**1. Provision required resources: the Azure SQL Database. Azure SQL → SQL databases → Create.**

| Setting | Value |
|---|---|
| Resource group | `cst8912-lab10` |
| Database name | `db8912` |
| Server | `sql8912lab10hry` (new), Canada Central |
| Authentication method | Use SQL authentication |
| Server admin login | `db8912hyeran` |
| Workload environment | Development |
| Compute + storage | General Purpose – Serverless, Standard-series (Gen5), 1 vCore, 32 GB storage |
| Backup storage redundancy | Locally-redundant backup storage |

![Create SQL Database Server](screenshots/04b-sql-server-new.png)

![Create SQL Database, Basics](screenshots/04a-sql-basics.png)

**Networking.** Public endpoint. "Allow Azure services and resources to access this server" Yes. "Add current client IP address" Yes.
- The Logic App connects to the server from inside Azure, so I set the first option to Yes. The second option is for the Query editor on my laptop.

![Create SQL Database, Networking](screenshots/04d-sql-networking.png)

**Review + create → Create.**
- Advanced data security: Not now. Use existing data: Blank.

![Review + create, Basics and Networking](screenshots/04d2-sql-review-1.png)

![Review + create, Security and cost](screenshots/04d3-sql-review-2.png)

- The deployment finished at 5:19 PM. The database is Online. The pricing tier is General Purpose – Serverless, Gen5, 1 vCore. The auto-pause delay is 1 hour.

![SQL Database deployment complete](screenshots/04e-sql-created.png)

![SQL database overview](screenshots/04f-sql-overview.png)

**2. Create Alerts table in SQL Database. Query editor.**

![CREATE TABLE in the Query editor](screenshots/05a-sql-create-table.png)

**3. Insert sample alert records.**
- Affected rows: 3.

![INSERT three rows](screenshots/05b-sql-insert.png)

**4. Validate table data.**
- The three rows are in the table. EmailSent is False.

![SELECT from dbo.Alerts](screenshots/05c-sql-select.png)

**5. Build Logic App workflow. Trigger: Recurrence, Interval 3, Frequency Minute.**

![Recurrence trigger, every 3 minutes](screenshots/06-t1-recurrence.png)

**Action 1: Get rows from SQL Server.**

![Add an action, SQL Server, Get rows (V2)](screenshots/06a0-add-get-rows.png)

- Authentication type SQL Server Authentication, with the server name, the database name, the username and the password.

![SQL connection](screenshots/06a-sql-connection.png)

- The connection `new_conn_de680` was created. I chose the table `Alerts`.

![Get rows (V2), table Alerts](screenshots/06b-get-rows.png)

**6. Loop through each alert. For each → value.**

![For each with the value output](screenshots/06c-for-each.png)

**7. Send email. Inside the For each: Send an email (V2).**
- To → ToAddress, Subject → MailSubject, Body → MailBody.

![Send an email (V2) with the dynamic content](screenshots/06d-send-email.png)

**8. Save and test.**

![The saved workflow](screenshots/06e-workflow-full.png)

- I received three emails at 5:37 PM: demoApp1, demoApp2 and demoApp3.

![Three emails in the inbox](screenshots/06f-emails-received.png)

- The run of 5:37 PM succeeded in 2.41 seconds.

![Run of 5:37 PM](screenshots/06g-run-succeeded.png)

- The workflow sends the same three emails every 3 minutes, so I disabled the Logic App after this run.

![Logic App disabled](screenshots/06h-logicapp-disabled.png)

## Task 2. Trigger email when daily folder file is missing

**1. Create Storage Account. Region: Canada Central.**

| Setting | Value |
|---|---|
| Resource group | `cst8912-lab10` |
| Storage account name | `st8912lab10hry` |
| Region | Canada Central |
| Performance | Standard |
| Redundancy | Locally redundant storage (LRS) |
| Enable hierarchical namespace | Not selected |
| Allow storage account key access | Enabled |

![Create a storage account, Basics](screenshots/07a-storage-basics.png)

![Create a storage account, Advanced](screenshots/07b-storage-advanced.png)

![Review + create, Security](screenshots/07b4-storage-review-security.png)

**2. Create a Container.**
- Name `dailyfiles`, private.

![New container](screenshots/07d0-container-new.png)

![Container dailyfiles](screenshots/07d-container-dailyfiles.png)

- I created the date folder later, when I uploaded the file for the second test.

**3. Create a Scheduled Logic App. Trigger: Recurrence, every day at 6:00 PM.**
- I created the second Logic App `la-8912-daily-file` with the same settings as the first one.

![Create Logic App 2, Basics](screenshots/08a-logicapp2-basics.png)

- Interval 1, Frequency Day, Time zone Eastern Time, At these hours 18, At these minutes 0. The preview says "Runs at 18:00 every day".

![Recurrence trigger, every day at 18:00](screenshots/09a-t2-recurrence-6pm.png)

**4. Use List Blobs to detect missing files.**
- Connection with Authentication type Access Key and the storage account name.

![Azure Blob Storage connection](screenshots/09b-blob-connection.png)

- Folder: the expression `concat('/dailyfiles/', utcNow('yyyy/MM/dd'))`.

![The folder expression](screenshots/09c2-list-blobs-expression-full.png)

![Lists blobs (V2) with the folder expression](screenshots/09c-list-blobs-expression.png)

**5. Add Condition or Error Handling. Send an email (V2), Configure run after → has failed.**

![Send an email (V2), Daily File Missing Alert](screenshots/09d-send-email-missing.png)

- In Settings → Run after, only "Has failed" is selected for Lists blobs (V2).

![Run after, Has failed](screenshots/09e2-run-after-failed.png)

- The code view shows the same: `"runAfter": { "Lists_blobs_(V2)": [ "FAILED" ] }`.

![Code view with runAfter](screenshots/09e-run-after-codeview.png)

![The saved workflow](screenshots/09f-workflow2-full.png)

**Test 1: the folder of today has no file.**
- I started the run with Run at 6:12 PM. The container was empty.

![Run started with the Run button](screenshots/10-t2-run-trigger.png)

- Lists blobs (V2) failed with NotFound, and Send an email (V2) ran.

![Run of 6:12 PM](screenshots/10a-t2-run-no-file.png)

- The folder was `/dailyfiles/2026/12/02`. The status code was 404: "Specified resource /dailyfiles/2026/12/02 not found."

![Inputs and outputs of Lists blobs (V2)](screenshots/10a2-list-blobs-error.png)

- The email "Daily File Missing Alert" arrived at 6:12 PM.

![The alert email in the inbox](screenshots/11d-alert-only-once.png)

**Test 2: the file is in the folder of today.**
- I uploaded `datafile.csv` with "Upload to folder" `2026/12/02`.

![Upload blob to the folder 2026/12/02](screenshots/11a-upload-to-folder.png)

![The file in dailyfiles / 2026 / 12 / 02](screenshots/11b-file-in-date-folder.png)

- I started the run again at 6:18 PM. Lists blobs (V2) succeeded and its output shows `/dailyfiles/2026/12/02/datafile.csv`. Send an email (V2) was skipped. No new email arrived.

![Run of 6:18 PM](screenshots/11c-t2-run-file-present.png)

**The folder name from step 2.**
- I also uploaded the file to a folder named `2026-12-02`, the date format of step 2. The container now has both folders.

![Upload blob to the folder 2026-12-02](screenshots/11e-upload-to-folder-hyphen.png)

![The two folders in the container](screenshots/11f-container-both-folders.png)

## Task 3. Monitor workflows using Azure Monitor

**Run history: status and duration.**
- The first Logic App has three runs. All of them are Succeeded. The durations are 2.41, 1.59 and 1.11 seconds.

![Run history of la-8912-sql-alert](screenshots/12b-la1-disabled-again.png)

**Run history: inputs and outputs of each step.**
- Get rows (V2): the output is the three rows of the table.

![Outputs of Get rows (V2)](screenshots/12e-run-get-rows-outputs.png)

- Send an email (V2), 1 of 3: the inputs are To, Subject and Body of the first row. The status code of the output is 200.

![Inputs and outputs of Send an email (V2)](screenshots/06g2-run-step-inputs-outputs.png)

- The failed step of Task 2 is in the screenshot "Inputs and outputs of Lists blobs (V2)" above.

**Log Analytics workspace.**
- I created the workspace `law-8912-lab10` in the same resource group. The pricing tier is Pay-as-you-go.

![Create Log Analytics workspace, Basics](screenshots/03a-law-basics.png)

![Create Log Analytics workspace, Review + Create](screenshots/03a2-law-review.png)

**Diagnostic settings: send logs to Log Analytics Workspace and Storage Account.**
- Logic app `la-8912-sql-alert` → Diagnostic settings → Add diagnostic setting. Name `diag-la-sql-alert`, category "Workflow runtime diagnostic events", Send to Log Analytics workspace.

![Diagnostic setting with the Log Analytics workspace](screenshots/03c-diag-setting-law.png)

- After I created the storage account in Task 2, I added "Archive to a storage account". I did not use the Event Hub. It is optional in the instructions.

![Diagnostic setting with the workspace and the storage account](screenshots/12a-diag-setting-law-storage.png)

![The saved diagnostic setting](screenshots/12a2-diag-settings-saved.png)

- I enabled the Logic App again and ran it at 6:25 PM to make new logs. There were two runs, and then I disabled it again.
- The storage account has a new container `insights-logs-workflowruntime` with the file `PT1H.json`.

![The log file in the storage account](screenshots/12c-storage-insights-logs.png)

**Use Log Analytics to run queries.**
- The query from the instructions returned no results.

![The query from the instructions](screenshots/12d1-law-query-instruction-no-results.png)

- I counted the rows by ResourceType. There are three values and 28 rows.

![Rows by ResourceType](screenshots/12d3-law-resourcetype-values.png)

- With `startswith "WORKFLOWS"` the query returns the 28 rows of the two runs at 6:25 PM. The category is WorkflowRuntime. The times in the screenshot are UTC (11:25 PM).

![The query with startswith](screenshots/12d2-law-query-result.png)

## Task 4. Clean up

**1. Delete all resources.**
- The resource group has the two Logic Apps, the three API connections (`office365`, `sql`, `azureblob`), the SQL server and the database, the storage account and the Log Analytics workspace.

![Resources in the resource group](screenshots/13a-rg-resources-before-delete.png)

**Resource group `cst8912-lab10` → Delete resource group.**
- The confirmation page lists 10 resources. The tenth one is the `master` database of the server. I typed the name and clicked Delete.

![Delete a resource group](screenshots/13b-rg-delete-confirm.png)

- After the delete, only `NetworkWatcherRG` is left in the subscription.

![Resource groups after the delete](screenshots/13c-rg-deleted.png)

## What I learned

- A Logic App workflow is one trigger and some actions. Each connector that I used (SQL Server, Office 365 Outlook, Azure Blob Storage) made an API connection in the resource group, so I had to delete these too.
- For each sends the emails at the same time. The emails arrived in the order 3, 1, 2, so the order of the rows is not kept.
- The workflow of Task 1 does not change the column EmailSent. Every run sends the same three emails again. To send each alert only once, the workflow also needs to update EmailSent.
- "Run after → has failed" makes the next action run only when the action before it fails. In the test with no file, Lists blobs (V2) failed with 404 and the email was sent. The run history still shows this run as Succeeded, so I have to open the run to see that a file was missing.
- `utcNow()` gives the date in UTC. At 6:00 PM in Ottawa the UTC date is still the same day. After 7:00 PM it is already the next day, so a later check would look in the folder of tomorrow.
- The diagnostic setting sends the same logs to two places. The log file was in the storage account about 2 minutes after the runs. In the Log Analytics workspace I can query the logs.
- The ResourceType of the Logic Apps logs is not only `WORKFLOWS`. Two runs made 28 rows: 4 for the runs, 4 for the triggers and 20 for the actions.
- The default workload of a new SQL database is Production (Hyperscale). For a lab I have to change it to Development first.
