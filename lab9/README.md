# Graded Lab Activity #9

**Azure SQL Database security: Defender for SQL, data classification and auditing**

| | |
|---|---|
| **Name** | Hye Ran Yoo |
| **Student number** | 041145212 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Date** | November 24, 2026 |

## What this lab does

I created one Azure SQL Database and turned on three security features that Microsoft gives for it. The lab shows how to protect against attacks, how to find and label sensitive data, and how to audit what happens on the database server.

1. Deploy an Azure SQL Database (Task 1). I create the database `db8912` on a new logical server `db8912demo` in Canada Central, with the sample data AdventureWorksLT.
2. Configure Advanced Data Protection (Task 2). I enable Microsoft Defender for SQL on the server. It has Vulnerability Assessment and Advanced Threat Protection, which protect against attacks such as SQL injection and data exfiltration.
3. Configure Data Classification (Task 3). The portal finds 15 columns with sensitive data and I accept the recommended labels, such as Confidential.
4. Configure Auditing (Task 4). I enable server-level auditing to a storage account with a retention of 5 days. Then I make one failed login, one successful login and one query, and I look at the audit records.
5. Clean up the resources (Task 5). I delete the resource group `cst8912-demo`.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 34, "padding": 8, "wrappingWidth": 480}, "themeVariables": {"fontSize": "15px"}}}%%
flowchart TB
    T1["<b>Task 1 · Deploy an Azure SQL Database</b><br/>Resource group cst8912-demo · Canada Central<br/>SQL server db8912demo (SQL authentication)<br/>Database db8912 · General Purpose – Serverless, 1 vCore · Sample data"]
    T2["<b>Task 2 · Advanced Data Protection</b><br/>SQL server → Microsoft Defender for Cloud → Enable<br/>Defender for SQL: On, enabled at the server-level<br/>Vulnerability Assessment + Advanced Threat Protection"]
    T3["<b>Task 3 · Data Classification</b><br/>Database → Data Discovery & Classification<br/>15 recommended columns → Accept → Save<br/>Labels: Confidential, Confidential – GDPR"]
    subgraph T4["Task 4 · Auditing"]
        direction LR
        A1["<b>Server auditing: ON</b><br/>Storage account db8912audithry<br/>Retention 5 days"]
        A2["<b>Query editor</b><br/>login failed → login OK → SELECT"]
        A3["<b>Audit records</b><br/>failed login · successful login · SELECT<br/>with sensitivity information"]
        A1 ==> A2 ==> A3
    end
    T5["<b>Task 5 · Clean up</b><br/>Delete resource group cst8912-demo<br/>(SQL server, 2 databases, storage account)"]
    T1 ==>|"enable Defender, 12:10 AM"| T2
    T2 ==>|"classify columns, 12:20 AM"| T3
    T3 ==>|"enable auditing, 12:35 AM"| T4
    T4 ==>|"delete everything, 12:55 AM"| T5
    classDef create fill:#E3F0FC,stroke:#0078D4,stroke-width:2px,color:#0B2A4A
    classDef defender fill:#E5F6EC,stroke:#2B8A3E,stroke-width:2px,color:#0E3B1B
    classDef classify fill:#F3E8FF,stroke:#6F42C1,stroke-width:2px,color:#2E1A47
    classDef audit fill:#FFF4E5,stroke:#D9480F,stroke-width:2px,color:#4A1E00
    classDef outside fill:#FFFFFF,stroke:#555555,stroke-width:2px,color:#222222
    class T1 create
    class T2 defender
    class T3 classify
    class A1,A2,A3 audit
    class T5 outside
    style T4 fill:#FFFBF5,stroke:#D9480F,stroke-dasharray:4 3,color:#4A1E00
```

The blue box is the database (Task 1). The green box is Defender for SQL (Task 2). The purple box is data classification (Task 3). The orange box is auditing (Task 4). Everything is in the resource group `cst8912-demo` in Canada Central.

**Where I set each part.**

| Task | Portal page | What I set |
|---|---|---|
| 1 | Azure SQL → SQL databases → Create | Resource group `cst8912-demo`, database `db8912`, new server `db8912demo`, SQL authentication, Development, locally-redundant backup, public endpoint with both firewall options Yes, Defender "Not now", Sample data |
| 2 | SQL server → Security → Microsoft Defender for Cloud | Enable Defender for SQL, read the server settings (pricing, Vulnerability Assessment, Advanced Threat Protection), look at Recommendations and Security alerts |
| 3 | SQL database → Security → Data Discovery & Classification | Classification tab → 15 recommendations → Select all → Accept → Save → Overview |
| 4 | SQL server → Security → Auditing | ON, Storage `db8912audithry` (new), Retention 5 days → Save. Then database Auditing page (view only), Query editor, View audit logs |
| 5 | Resource group → Delete resource group | `cst8912-demo` with the SQL server, the two databases and the storage account |

## Changes from the instructions

| Instruction | What I did | Why |
|---|---|---|
| Task 1, Method 2: load the template file from the MicrosoftLearning AZ500 GitHub link | Used Method 1 (the portal) | The link returns "404 Not Found". The repository is no longer on GitHub. The instructions let me choose one of the two methods. |
| Method 1, step 1: "choose single database under sql databases in sql deployment option" | Azure SQL → Azure SQL Database → SQL databases → + Create | The portal no longer shows the "Select SQL deployment option" page. The Azure SQL start page now shows a Hyperscale card, and the old page address goes to the same start page. |
| Resource group is written three ways: `cst8912-demo`, `CST8912demo`, `CST8912` | `cst8912-demo` | I used the name from step 1 of Method 1. It is also the name I used in Lab 4. |
| Username `db8912yourname` | `db8912hyeran` | Same format as the instructions. |
| Workload environment: Development | The default was Production, so I changed it to Development | With Production the compute was Hyperscale with 2 vCores and a HA replica (about 640 USD per month) and "Locally-redundant backup storage" was greyed out. With Development the compute became General Purpose – Serverless, 1 vCore, and I could choose locally-redundant backup. |
| Task 2, step 2: "Enabled at the subscription-level (Configure)" | The page says "Enabled at the server-level" and the link is "Settings >" | I enabled Defender on the server page, so it applies to this server only. The portal text changed. |
| Task 3, step 4: "We have found 15 columns with classification recommendations" | The banner says "Found 15 columns with classification recommendations →" | Only the text is different. The number 15 is the same. |
| Task 4, step 6: Storage account → Create new | The first try failed with `AccountKindNotSupported – Account Kind Storage is not supported`. I created the account again with Account kind StorageV2 (general purpose v2) | The default in the "Create new" panel is Storage (general purpose v1), and this kind cannot be created any more. I read the error with a Cloud Shell deployment operation query. |
| Task 4, step 11: "Query editor (preview)" | The new Query editor, SQL authentication tab | The portal has a new Query editor (the old one is now "Classic experience (preview)"). The default tab is Microsoft Entra, so I changed to the SQL authentication tab to sign in with the server admin login. |
| Task 5: delete all the resources | Before the delete I checked in Cloud Shell that all four resources were in `cst8912-demo` | The "Create new" storage panel in Task 4 had no resource group field, so I wanted to be sure the storage account was not in another group. |

## Before Task 1. Check what my subscription can use

- I ran read-only commands in Cloud Shell before I created anything.
- Azure SQL Database is available in Canada Central, and the serverless 1 vCore size (GP_S_Gen5_1) is available. The regional vCore quota is 0 of 40.
- The server name `db8912demo` and the storage account name `db8912audithry` were free.
- The Defender for SQL plan of the subscription was Free, with a 30-day trial not used yet.

![SQL Database region and quota in Cloud Shell](screenshots/00a-precheck-sql-region-quota.png)

![Names and Defender plan in Cloud Shell](screenshots/00b-precheck-names-defender.png)

## Task 1. Deploy an Azure SQL Database (Method 1)

**Azure SQL → Azure SQL Database → SQL databases → Create.**

![Azure SQL menu, SQL databases](screenshots/01-sql-databases-menu.png)

**Basics.**

| Setting | Value |
|---|---|
| Subscription | Azure for Students |
| Resource group | `cst8912-demo` (new) |
| Database name | `db8912` |
| Server | `db8912demo` (new), Canada Central |
| Authentication method | Use SQL authentication |
| Server admin login | `db8912hyeran` |
| Want to use SQL elastic pool? | No |
| Workload environment | Development |
| Compute + storage | General Purpose – Serverless, Standard-series (Gen5), 1 vCore, 32 GB storage (unchanged) |
| Backup storage redundancy | Locally-redundant backup storage |

![Create SQL Database Server](screenshots/01b-sql-server-new.png)

![Create SQL Database, Basics](screenshots/01a-sql-basics.png)

**Networking.** Public endpoint. "Allow Azure services and resources to access this server" Yes. "Add current client IP address" Yes.

![Create SQL Database, Networking](screenshots/02-sql-networking.png)

**Security.** Enable Microsoft Defender for SQL: Not now.
- On the same tab, Transparent data encryption uses the service-managed key by default. This is the encryption at rest from the introduction of the lab. I did not change it.

![Create SQL Database, Security](screenshots/03-sql-security.png)

**Additional settings.** Use existing data: Sample. The sample database is AdventureWorksLT.

![Create SQL Database, Additional settings](screenshots/04-sql-additional-sample.png)

**Review + create → Create.**

![Review + create, Basics](screenshots/05a-sql-review-create.png)

![Review + create, Networking and Security](screenshots/05b-sql-review-create-2.png)

![Review + create, Additional settings](screenshots/05c-sql-review-create-3.png)

- The deployment finished at 12:01 AM.

![Deployment complete](screenshots/05d-deployment-complete.png)

- The database `db8912` is Online in Canada Central. The pricing tier is General Purpose – Serverless, Gen5, 1 vCore. The auto-pause delay is 1 hour.

![SQL database overview](screenshots/05e-sql-db-overview.png)

## Task 2. Configure Advanced Data Protection

**SQL server `db8912demo` → Security → Microsoft Defender for Cloud.**
- The page says "After enabling, you will be charged $15/Instance/Month". I clicked Enable.

![Microsoft Defender for Cloud, before enabling](screenshots/06a-defender-enable.png)

- After about one minute: Microsoft Defender for SQL is On, "Enabled at the server-level".

![Microsoft Defender for SQL is On](screenshots/06b-defender-enabled.png)

**Settings > (the "Configure" link in the instructions).**
- Microsoft Defender for SQL costs 15 USD per server per month. It includes Vulnerability Assessment and Advanced Threat Protection. The first 30 days are a free trial.
- Vulnerability Assessment is enabled with the express configuration. All databases are scanned every week.
- Advanced Threat Protection alert emails are sent by Defender for Cloud.
- I did not change anything on this page.

![Server settings of Defender for SQL](screenshots/06c-defender-server-settings.png)

**Recommendations and Security alerts.**
- Both are 0. The server is new, so there are no findings yet.

![Recommendations (0)](screenshots/06d-defender-recommendations.png)

![Security Alerts (0)](screenshots/06e-defender-security-alerts.png)

## Task 3. Configure Data Classification

**SQL server → Settings → SQL databases → `db8912`.**

![SQL databases of the server](screenshots/07-sql-databases-list.png)

**Security → Data Discovery & Classification → Classification tab.**
- The banner says "Found 15 columns with classification recommendations". There were no classified columns yet.

![Classification tab with the banner](screenshots/07a-classification-banner.png)

**Click the banner and review the 15 recommendations.**

| Information type | Columns | Sensitivity label |
|---|---|---|
| Name | Customer.FirstName, Customer.LastName | Confidential – GDPR |
| Contact Info | Customer.EmailAddress, Customer.Phone, Address.AddressLine1, Address.AddressLine2, Address.City, Address.PostalCode, CustomerAddress.AddressType | Confidential |
| Credentials | Customer.PasswordHash, Customer.PasswordSalt, dbo.ErrorLog.UserName | Confidential |
| Financial | SalesOrderHeader.AccountNumber, SalesOrderHeader.TaxAmt | Confidential |
| Credit Card | SalesOrderHeader.CreditCardApprovalCode | Confidential |

![The 15 recommended columns](screenshots/07b-recommendations-list.png)

**Select all → Accept selected recommendations.**

![Select all](screenshots/07c-select-all-accept.png)

- After Accept the page shows 15 classified columns. The green line on each row means they are not saved yet.

![15 classified columns before Save](screenshots/07d-accepted-before-save.png)

**Save.**

![Classification saved](screenshots/07e-classification-saved.png)

**Overview tab.**
- Classified columns 15, tables containing sensitive data 5, unique information types 5. The charts show the label distribution and the information type distribution.

![Data Discovery & Classification overview](screenshots/07f-classification-overview.png)

## Task 4. Configure Auditing

**SQL server → Security → Auditing.**

![Server auditing before enabling](screenshots/08-server-auditing-off.png)

**Enable Azure SQL Auditing: ON → Storage → Subscription Azure for Students → Storage account: Create new.**
- The first try with the default account kind failed. The error was `AccountKindNotSupported: Account Kind Storage is not supported`.

![Create storage account, default account kind v1](screenshots/08x0-audit-storage-v1-panel.png)

![Failed to create storage account](screenshots/08x-audit-storage-create-failed.png)

![Error details in Cloud Shell](screenshots/08x2-storage-failed-detail.png)

- I created the storage account again with the account kind StorageV2 (general purpose v2).

| Setting | Value |
|---|---|
| Name | `db8912audithry` |
| Account kind | StorageV2 (general purpose v2) |
| Performance | Standard |
| Replication | Locally redundant storage (LRS) |
| Minimum TLS version | Version 1.2 |

![Create storage account, StorageV2](screenshots/08a-audit-storage-create-new.png)

**Advanced properties → Retention (Days): 5.** Storage access key: Primary (default).

![Server auditing settings](screenshots/08b-server-auditing-settings.png)

**Save.** The notification says "Successfully saved Auditing settings for server: db8912demo".

![Server auditing saved](screenshots/08c-server-auditing-saved.png)

**SQL server → SQL databases → `db8912` → Security → Auditing.**
- The page says "Server-level Auditing: Enabled". The note says that if auditing is enabled on the server, it always applies to the database. I left the database-level switch off, as the instructions say.

![Database auditing page](screenshots/09-db-auditing.png)

**Query editor → SQL authentication.**
- First I signed in with a wrong password on purpose. The message was "The username or password is incorrect".

![Login failed](screenshots/10a-query-login-failed.png)

- Then I signed in with the right password and ran this query. It reads four of the columns I classified in Task 3.

```sql
SELECT TOP 10 FirstName, LastName, EmailAddress, Phone
FROM SalesLT.Customer;
```

- The query succeeded with 10 rows.

![Query succeeded](screenshots/10b-query-success-result.png)

**Auditing → View audit logs.**
- Server audit: at 12:45:25 AM one `DATABASE AUTHENTICATION FAILED` (Failed), at 12:46:04 AM `DATABASE AUTHENTICATION SUCCEEDED` and `BATCH COMPLETED`, and at 12:46:26 AM `BATCH COMPLETED` for my query. The principal name is `db8912hyeran` on every row.

![Audit records, Server audit](screenshots/11a-audit-logs-server.png)

- The failed login record: application `WQE_Azure SQL Query Editor v2`, status Failed, `error_code 18456, error_state 8` (wrong password).

![Audit record of the failed login](screenshots/11b-audit-record-failed.png)

- The SELECT record: the statement is my query, and the Sensitivity information shows the labels of the columns I read: Confidential – GDPR (Name) and Confidential (Contact Info).

![Audit record of the SELECT with sensitivity information](screenshots/11c-audit-record-select.png)

- Database audit: "No audit records found". This is expected, because I did not enable database-level auditing.

![Audit records, Database audit](screenshots/11d-audit-logs-database.png)

## Task 5. Clean up the resources

- Before the delete I checked in Cloud Shell. The resource group `cst8912-demo` had four resources: the SQL server `db8912demo`, the databases `db8912` and `master`, and the storage account `db8912audithry`. The storage account was in the same group, in Canada Central, kind StorageV2. The Defender for SQL plan of the subscription was still Free.

![Check before the delete in Cloud Shell](screenshots/12-precheck-before-delete.png)

![Resources in the resource group](screenshots/12a-rg-resources-before-delete.png)

**Resource group `cst8912-demo` → Delete resource group.**
- The confirmation page lists the four resources. I typed the name and clicked Delete.

![Delete a resource group](screenshots/12b-rg-delete-confirm.png)

- After the delete, only `NetworkWatcherRG` is left in the subscription. In Cloud Shell the Defender for SQL plan is Free, and the Standard plans are the same two as before the lab (Discovery and FoundationalCspm).

![Resource group deleted](screenshots/12c-rg-deleted.png)

## What I learned

- Server-level auditing records every database on the server. Database-level auditing is a separate switch. I did not turn it on, so the Database audit list was empty.
- Classification does not change the data. It only adds a label to a column. But the label follows the data into the audit record, so I can see who read confidential data and when, just from the audit log.
- Failed logins are recorded too. This is how an administrator can see someone trying many passwords.
- Microsoft Defender for SQL is two things together: Vulnerability Assessment finds weak settings before an attack, and Advanced Threat Protection alerts on attacks such as SQL injection while they happen. It costs 15 USD per server per month, and the first 30 days are free.
- Encryption at rest (Transparent data encryption) was already on with a service-managed key when I created the database. I did not need to do anything for it.
- The portal changed a lot compared with the lab document (no deployment option page, Production as the default workload, no general purpose v1 storage, a new Query editor). I kept the values from the instructions and wrote the differences in the table above.

## References

1. Lab document: CST8912 Graded Lab Activity #9 (Brightspace).
2. Microsoft Learn, "Azure SQL Database auditing" – retention, server-level versus database-level auditing.
3. Microsoft Learn, "Data Discovery & Classification" – information types and sensitivity labels.
