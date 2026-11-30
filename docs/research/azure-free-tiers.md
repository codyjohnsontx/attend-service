# Azure free account and always-free tiers for attend-service

Research ticket: https://github.com/codyjohnsontx/attend-service/issues/8
Date read: 2026-11-30 (all pages fetched live on this date; each figure cites the page it came from and that page's `ms.date` where one exists)
Currency: USD, pay-as-you-go retail, East US unless stated. Prices on azure.microsoft.com pricing pages render client-side and came back as `$-` to a non-browser fetch, so every unit price below was read from Microsoft's Azure Retail Prices API (`https://prices.azure.com/api/retail/prices`, region `eastus`, type `Consumption`) instead. That API is the data source behind the pricing pages; where a Learn page states the same figure it is cited as well. Anything not confirmed on a Microsoft page is marked **unverified**.

Out of scope (separate ticket): Entra ID and Power Automate licensing.

## Answer in one paragraph

Every compute, data, and telemetry piece of this stack has an always-free path that does not depend on the 30-day $200 credit or the 12-month window: App Service F1 (60 CPU-minutes/day, 1 GB RAM, 1 GB storage, Linux or Windows, .NET 10 LTS), Azure SQL Database free tier (100,000 vCore-seconds + 32 GB data + 32 GB backup per month for the life of the subscription, with an "auto-pause at the limit" switch so it cannot bill), Azure Functions Consumption (1M executions + 400,000 GB-s/month) or Flex Consumption (250,000 executions + 100,000 GB-s/month) for the nightly timer, Application Insights via Log Analytics (first 5 GB/month per billing account free, 90-day retention included), Static Web Apps Free for the React build (100 GB bandwidth, 2 custom domains, free TLS), and GitHub Actions (free for public repos on standard hosted runners) with OIDC so no Azure secret is stored in GitHub. The only lines that are never $0 are metered pennies: the storage account Functions requires (Azure Files content share on Windows Consumption at $0.06/GB-month plus blob/table transactions), the Blob drop itself ($0.0208/GB-month hot LRS, $0.05 per 10,000 writes, $0.004 per 10,000 reads), and Key Vault if used ($0.03 per 10,000 operations, no free tier). At demo scale those total well under $1/month, and nothing in the stack relies on a 12-month-only item, so the bill is the same before and after month 12. The free account itself needs a non-prepaid credit or debit card, a phone number, and a Microsoft or GitHub account; the card is not charged (a temporary $1 authorization may appear), the $200 spending limit disables the subscription when it is exhausted or on day 31 rather than billing, and the owner must upgrade to pay-as-you-go to keep anything running past day 30. Budgets are alerts only; they never stop resources. The free-account page as fetched today lists only six "12 months" products (Container Registry, B-series VMs, PostgreSQL, MySQL, SQL Managed Instance, Azure Vision); Blob Storage, Azure Files and Key Vault do not appear in it, so the old "5 GB blob free for 12 months" line should be treated as unverified for new accounts.

## Cost table at demo scale

Demo scale assumed: one API app, one React front end, one 32 GB-max SQL database that is actually a few MB, one nightly import of a few small files, a handful of interactive sessions a day, telemetry well under 1 GB/month.

| Line | Service / SKU | Days 1-30 (credit, spending limit on) | Month 2 to 12 (pay-as-you-go) | Month 13+ | Where the cost appears / notes |
|---|---|---|---|---|---|
| API + React static build | App Service F1 (Linux) | $0 | $0 | $0 | Always free. 60 CPU-min/day, 1 GB RAM, 1 GB storage, no custom domain, no Always On. Upgrade path: B1 Linux $0.017/hr (about $12.41/mo) [Retail API]. |
| React front end (alternative to serving it from F1) | Static Web Apps Free | $0 | $0 | $0 | Always free. 100 GB/month bandwidth per subscription, 2 custom domains, free TLS, 250 MB per environment. Linking an App Service API needs Standard ($9/app/month) [Retail API, eastus2]. |
| Database | Azure SQL Database free tier (GP serverless Gen5) | $0 | $0 | $0 | Always free for the life of the subscription: 100,000 vCore-s + 32 GB data + 32 GB backup per month. With `freeLimitExhaustionBehavior=AutoPause` it cannot bill. If switched to `BillOverUsage`: $0.521758 per vCore-hour (= $0.000145/vCore-s) and $0.115/GB-month beyond 32 GB [Retail API]. |
| Nightly import job | Azure Functions Consumption (Windows) or Flex Consumption (Linux) | $0 compute | $0 compute | $0 compute | Free grant 1M executions + 400,000 GB-s (Consumption) or 250,000 executions + 100,000 GB-s (Flex). One run a night is far inside both. |
| Functions host storage account | Storage GPv2 LRS (required by Functions) | $0.00-0.10 (from credit) | $0.00-0.10 | $0.00-0.10 | Not covered by the Functions free grant. Azure Files content share (Windows Consumption) $0.06/GB-month for the app content (tens of MB), plus host blob/table transactions at $0.004 per 10,000. Flex Consumption uses a blob container instead of Files. **Estimate, unverified as a total.** |
| Blob drop for the parts file | Blob Storage, Hot LRS, GPv2 | < $0.01 (from credit) | < $0.01 | < $0.01 | $0.0208/GB-month; writes $0.05 per 10,000; reads and other ops $0.004 per 10,000 [Retail API]. A few MB and a few hundred operations a month. No 12-month free line appears on today's free-account page (**unverified**, see section 5). |
| Secrets | Option A: App Service app settings + managed identity | $0 | $0 | $0 | App settings are encrypted at rest; managed identity to SQL and Storage removes the secrets entirely. |
| Secrets | Option B: Key Vault Standard | ~$0.00 (from credit) | ~$0.00 | ~$0.00 | No free tier. $0.03 per 10,000 operations [Retail API]. App Service refetches each referenced secret every 24 h: 5 secrets x 30 days = 150 ops, about $0.0005/month. |
| Telemetry | Application Insights (workspace-based) | $0 | $0 | $0 | First 5 GB/month per billing account free (Analytics Logs, pay-as-you-go), then $2.30/GB [Retail API]. 90 days interactive retention included for App Insights tables; $0.10/GB-month beyond. |
| CI/CD | GitHub Actions, public repo | $0 | $0 | $0 | Standard GitHub-hosted runners are free for public repos. OIDC: no stored Azure secret. |
| CI/CD alternative | Azure DevOps Pipelines | $0 | $0 | $0 | Public projects are retired. Private: 1 Microsoft-hosted parallel job, 1,800 min/month, granted once the org is linked to an Azure subscription; extra hosted job $40/month. |
| Sign-up | Card verification | $0 (temporary $1 authorization, reversed) | - | - | One-time hold, not a charge. |
| **Total** | | **$0 billed** (pennies consumed from the $200 credit) | **about $0.05 to $0.50/month** | **same as months 2-12** | Nothing in this stack uses a 12-month-only allowance, so month 13 does not change the bill. |

What is not in the table because it was not verified on a Microsoft page today: outbound data transfer (egress) pricing and any free egress allowance; the table assumes demo traffic too small to matter.

## 1. The free account

Source pages: Azure free account page https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account (no `ms.date`; read 2026-11-30, also reached via https://azure.microsoft.com/en-us/free/); "Avoid charges with your Azure free account" https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/avoid-charges-free-account (ms.date 2026-03-03); "Azure spending limit" https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/spending-limit (ms.date 2026-04-29); "Upgrade your Azure account" https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/upgrade-azure-subscription (ms.date 2026-06-25); "Create and manage budgets" https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets (ms.date 2025-06-26); "Monitor and track Azure free service usage" https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/check-free-service-usage (ms.date 2026-06-15).

Sign-up requirements (free account page):
- "a phone number, a credit card or a debit card (non-prepaid), and a Microsoft account or a GitHub account". Only credit cards are accepted in Hong Kong and Brazil. Country/region must match the billing address.
- Phone and card are used for identity verification. "A temporary one-dollar (or equivalent) authorization hold may appear on your card during verification and is then removed."
- "We'll never charge you unless you decide to move to pay-as-you-go pricing."
- Available only to new Azure customers; one free account and one $200 credit per new customer.
- No card-free path exists on this page. Azure for Students is out of scope for this ticket (a Microsoft Q&A answer says it needs an academic email and no card, but that is community content, not a Microsoft page: **unverified**).

Credit and window:
- $200 credit "to use on Azure services within 30 days". Must move to pay-as-you-go within 30 days or when the credit is used up, whichever comes first.
- Upgrading early keeps the remaining credit for the full 30 days from sign-up (upgrade page: "if you signed up on November 1 and upgrade on November 5, any unused credits will be available until November 30").
- Credit cannot be spent on Marketplace offers, Spot VMs, Azure Hybrid Benefit, or sovereign clouds.

Free for 12 months vs always free (free account page as rendered today):
- 12 months (new customers only), the full list shown: Azure Container Registry (1 Standard registry, 100 GB, 10 webhooks); Virtual Machines (750 hours each of B1s, B2pts v2, B2ats v2); Azure Database for PostgreSQL and for MySQL (750 hours Flexible Server B1MS, 32 GB storage, 32 GB backup each); Azure SQL Managed Instance (720 vCore-hours of a 4- or 8-vCore GP instance, 64 GB data, 64 GB backup); Azure Vision (5,000 transactions each S1/S2/S3). Cloud Shell's card is badged "Always" but its text says "5 GB free storage in Azure Files for 12 months".
- Always free, items relevant here: App Service "up to 10 web/API apps, 1 GB storage, 1 hour per day"; Azure Functions "1 million requests"; Azure SQL Database "100,000 vCore seconds of serverless usage per month, 32 GB storage"; Static Web Apps "100 GB bandwidth per subscription, 2 custom domains, 0.5 GB storage per app"; Azure Monitor "free amounts vary by feature"; Azure DevOps "5 users, unlimited private Git repos"; Container Apps 180,000 vCPU-s, 360,000 GiB-s, 2M requests.
- **Not on the page:** Blob Storage (the historical "5 GB LRS hot block blob, 20,000 reads, 10,000 writes" line), Azure Files as its own entry, Key Vault, Bandwidth, Load Balancer, Public IP, Service Bus. The page uses a carousel and a "See all free services" link whose target (https://azure.microsoft.com/en-us/pricing/free-services) renders its list client-side and came back empty, so the list above may be incomplete. Treat the 12-month Blob Storage line as **unverified** for a new account today. This is a change from the offer most older write-ups describe.

Spending limit (spending-limit page):
- All new free accounts have the spending limit on by default, equal to the credit (USD 200). It cannot be changed to another amount; it can only be removed. "Custom spending limits aren't available."
- When reached: "the services that you deployed are disabled for the rest of that billing period"; VMs are stopped and deallocated; "The data in your storage accounts are available as read-only."
- The limit is only available on credit-bearing subscriptions. "The spending limit isn't available for subscriptions with commitment plans or with pay-as-you-go pricing." Upgrading to pay-as-you-go removes it; it cannot be re-enabled on pay-as-you-go.
- "A spending limit doesn't prevent all charges": Marketplace external services (examples given: Visual Studio licenses, Entra ID P1/P2, support plans, most third-party services) bill separately even with the limit set.

Budgets (budgets tutorial): "Notifications are triggered when the budget thresholds are exceeded. Resources aren't affected, and your consumption isn't stopped." Cost data is "typically available within 8-24 hours and budgets are evaluated against these costs every 24 hours". A budget can call an Action Group, which can trigger automation (for example a Function or runbook that stops resources); that automation is something the owner builds. New subscriptions may need up to 48 hours before budgets can be created.

Day 31 without upgrade (avoid-charges page): "Your subscription and services are disabled when your credit runs out or expires at the end of 30 days. To continue using Azure services, you must upgrade your account." After upgrade "you'll have continued access to free services for 12 months and you get charged only for usage beyond the free services and quantities." The upgrade page adds the warning that disabled non-free resources are re-enabled on upgrade and start billing. How long a disabled free subscription's data is retained before deletion was not verified on a Microsoft page today (**unverified**).

Checking free usage: the subscription overview shows a "Free services for 12 months" table with Meter, Usage/Limit, and Status (Not in use / Exceeded on date / Unlikely to Exceed / Exceeds on date). Usage appears one to two days late. "Free services are only available for the subscription that was created when you signed up for your Azure free account."

2025-2026 changes observed on Microsoft pages (verified by reading them today):
- The 12-month list is now six products (above); the storage, Key Vault, bandwidth and similar lines are absent.
- The Azure SQL Database free tier is "available with most Azure subscription types" and is "for the lifetime of your subscription", explicitly distinguished from "the previous Azure free account offer" (free-tier page, ms.date 2026-10-30). Azure for Students Starter is not supported.
- Azure DevOps public projects are retired; existing ones convert to private in 2027 (concurrent-jobs page, ms.date 2026-06-19).
- GitHub Actions included usage for private repos is now expressed as "$12 USD of included compute usage per month" on the Free plan, not as a minute count (see section 8).
- .NET 8 LTS reaches end of support 2026-11-10; the current LTS is .NET 10 (see section 2). Azure Functions in-process model support ended 2026-11-10; Linux Consumption plan retires 2028-09-30 (see section 4).
- Static Web Apps Dedicated plan retired 2025-10-31 (plans page).

## 2. App Service F1 and Static Web Apps Free

Sources: "Azure subscription and service limits" App Service table https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#app-service-limits (read 2026-11-30); App Service pricing Windows https://azure.microsoft.com/en-us/pricing/details/app-service/windows/ and Linux https://azure.microsoft.com/en-us/pricing/details/app-service/linux/ (prices masked, footnotes readable); "Configure an App Service app" https://learn.microsoft.com/en-us/azure/app-service/configure-common (ms.date 2026-11-06); "Quotas and metrics" https://learn.microsoft.com/en-us/azure/app-service/web-sites-monitor (ms.date 2025-03-31); Quickstart ASP.NET https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore (ms.date 2025-12-15); .NET support policy https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core; App Service language support policy https://learn.microsoft.com/en-us/azure/app-service/language-support-policy (ms.date 2026-02-12); SWA plans https://learn.microsoft.com/en-us/azure/static-web-apps/plans (ms.date 2025-01-28); SWA quotas https://learn.microsoft.com/en-us/azure/static-web-apps/quotas (ms.date 2024-05-30); SWA APIs overview https://learn.microsoft.com/en-us/azure/static-web-apps/apis-overview (ms.date 2024-10-02); SWA Functions APIs https://learn.microsoft.com/en-us/azure/static-web-apps/apis-functions (ms.date 2022-06-14).

F1 limits (service-limits table, Free column):
- Apps per plan: 10; plans per region: 10; compute: Shared; scale-out: 1 shared instance.
- CPU time: 3 minutes per 5-minute window, 60 minutes per day. Memory: 1,024 MB per plan per hour. Storage: 1 GB. Bandwidth: 165 MB per day (footnote: applies to the Free tier).
- Architecture: 32-bit (configure-common: switching a Windows app to 64-bit "doesn't increase the tier's resource quotas").
- Custom domains: 0 (azurewebsites.net subdomain only). Custom-domain SSL: not supported; the wildcard cert for `*.azurewebsites.net` is available by default, so HTTPS on the default hostname works. Pricing page footnote: "Free and shared service plans do not support SSL" (meaning custom-domain certificates, Basic and up).
- Deployment slots: not available (Standard starts at 5). Always On: not available (Basic and above). Autoscale, VNet integration, private endpoints, backups: not available.
- Pricing page footnotes: "There is no SLA for free plan and it is metered on a per app basis", "Use of free plan for production workloads is not supported", intended "for trials, experimentation, and learning".
- Linux F1 exists: the Linux pricing page lists F1 (Shared, 60 CPU minutes/day, 1 GB memory, 1 GB storage) and the limits table marks "Linux code-only and containers: supported" for Free. Retail API: both "Azure App Service Free Plan" (Windows) and "Azure App Service Free Plan - Linux" F1 meters are $0.00/hour, eastus. Tier above: B1 Linux $0.017/hour, B1 Windows $0.075/hour, Shared D1 Windows $0.013/hour (eastus).

Quota enforcement (web-sites-monitor): "If an app exceeds the CPU (Short), CPU (Day), or Bandwidth quota, the app is stopped until the quota resets. During this time, all incoming requests result in an HTTP 403 error." CPU (Day) and Bandwidth reset "every 24 hours at midnight UTC"; CPU (Short) every five minutes. Memory quota exceeded: "it stops temporarily". Filesystem exceeded: writes fail. Note: Free/Shared "run on the same Azure virtual machines as other App Service apps. Some apps might belong to other customers."

Idle unload (configure-common): "When Always On is turned off (default), the app is unloaded after 20 minutes without any incoming requests." Always On "is required for continuous WebJobs or for WebJobs that a cron expression triggers" and is a Basic-and-above feature. This is why a timer inside the F1 API is unreliable (section 4).

.NET LTS and React on one F1 app:
- Current LTS is .NET 10 (released 2025-11-11, support to 2028-11-14). .NET 8 and .NET 9 end support 2026-11-10 (dotnet.microsoft.com support table, read today). The App Service quickstart (ms.date 2025-12-15) targets ".NET 10.0 (Long Term Support)", offers Windows or Linux, and tells the reader to pick "Free (F1)" for the plan (VS Code and portal paths). App Service "follows community support timelines" (language-support-policy), so .NET 10 is the version to target.
- Serving the React build from the same ASP.NET Core app is ordinary static-file hosting (`wwwroot` plus a SPA fallback) and counts against the 1 GB storage and 60 CPU-min/day of that one F1 app. Nothing on the Microsoft pages read today forbids it. The trade-off is CPU: the API's cold start after a 20-minute idle unload and every page load share the 60-minute daily budget, and exceeding it returns HTTP 403 until midnight UTC. Putting the React build on Static Web Apps Free removes static traffic from that budget.

Static Web Apps Free (plans and quotas pages):
- Plan features: web hosting, GitHub and Azure DevOps integration, globally distributed static content, "Free, automatically renewing SSL certificates", 3 staging environments per app, 250 MB per environment (500 MB total), 2 custom domains per app, APIs via managed Azure Functions, preconfigured auth providers only, no private endpoints, no SLA.
- Subscription quotas: 100 GB included bandwidth per month on Free (overage "Unavailable", meaning the site is throttled rather than billed; Standard overage is $0.20/GB), 10 apps per subscription on Free, 15,000 files, 30 MB request size limit.
- Linked API: "Bring your own APIs is only available in the Azure Static Web Apps Standard plan." That includes linking an App Service. On Free the only server-side option is managed functions, which are HTTP-only, have no managed identity and no Key Vault references, and the apis-functions page (ms.date 2022-06-14, stale) lists .NET 6/7/8 for managed functions. So on Free the React app calls the F1 API cross-origin and the API needs CORS configured; the `/api` same-origin proxy needs Standard ($9.00 per app per month, Retail API eastus2 "Static Web Apps Standard App", 1/Month).
- Plans can be switched between Free and Standard in the portal without redeploying.

## 3. SQL: Azure SQL Database free tier, serverless behaviour, local SQL Server

Sources: "Build and test apps with the Azure SQL Database free tier" https://learn.microsoft.com/en-us/azure/azure-sql/database/free-tier (ms.date 2026-10-30); free tier FAQ https://learn.microsoft.com/en-us/azure/azure-sql/database/free-tier-faq (ms.date 2026-10-30); serverless overview https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview (ms.date 2026-09-14); auto-pause and auto-resume https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-auto-pause-resume (ms.date 2026-09-15); serverless billing https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-billing (ms.date 2026-07-28); Docker quickstart https://learn.microsoft.com/en-us/sql/linux/install-upgrade/quickstart-install-docker (ms.date 2026-05-07); EF Core SQL Server provider https://learn.microsoft.com/en-us/ef/core/providers/sql-server/ (ms.date 2026-06-09).

The free tier:
- "For each database, you get 100,000 vCore seconds, 32 GB of data, and 32 GB of backup storage free per month for the lifetime of your subscription. Each Azure subscription allows you to create up to 10 free tier General Purpose databases."
- "Unlike the previous Azure free account offer, the free tier is available with most Azure subscription types. Microsoft Azure for Students Starter isn't supported." FAQ: "Is the free tier available for a limited time? No."
- Created as General Purpose, serverless, Gen5, 2 vCores with `useFreeLimit=true` (CLI: `--use-free-limit true --free-limit-exhaustion-behavior AutoPause|BillOverUsage`; "Without this parameter, you create a billable serverless database"). FAQ: with auto-pause behaviour "the database is limited to 4 vCores and 32 GB", point-in-time restore is 7 days, backups are locally redundant, no LTR, no Data Sync, Elastic Jobs, DNS alias, elastic pool, or failover group.
- Monthly limit behaviour, chosen per database: "Auto-pause the database until next month stops charges, but the database is inaccessible until the allowance resets at the start of the next calendar month." Or "Continue using database for additional charges keeps the database online and bills overages at standard General Purpose serverless rates. You can't switch back to the auto-pause option." The portal creates the database "with default settings, including the option to pause the database when the free limits are reached".
- "The free tier databases automatically pause after 15 minutes of inactivity. The auto-pause delay is fixed and can't be changed." Open connections (SSMS, VS Code mssql, Object Explorer) prevent pausing and keep burning vCore-seconds. Unused seconds do not roll over; they reset at the start of each calendar month.
- No SLA. Cannot restore or convert an existing database into the free tier; cannot copy a free database without first converting it to paid. Region of the first free database applies to all free databases in the subscription.
- Monitoring: the database Overview shows "Free monthly vCore amount"; a metric alert on "Free amount remaining" below 10,000 vCore-s is free to create.

How fast 100,000 vCore-seconds go (serverless billing page): compute billed each second = max(min vCores, vCores used, min memory GB / 3, memory used GB / 3). For a 4-max / 0.5-min configuration the doc's example gives 2.1 GB minimum memory, so the floor is 0.7 vCore per second while online, even when idle before the 15-minute pause. Derived from that figure (the exact minimum memory for the free tier's 2-vCore default was **not verified** on a Microsoft page): one wake-up costs at least 15 min x 60 x 0.7 = 630 vCore-s; 100,000 vCore-s buys about 39.7 hours online per month, about 1.3 hours a day. Three wake-ups a day of about 20 minutes each (demo use plus the nightly job) is roughly 75,600 vCore-s/month, inside the grant. Anything that touches the database continuously (an App Service health check that queries SQL, an availability test, a dashboard left open) keeps it online 24 x 7 at about 0.7 x 86,400 = 60,480 vCore-s per day and exhausts the grant in under two days. Design rule: nothing may poll the database.

Paid overage rates if `BillOverUsage` is ever chosen (Retail API, eastus): "SQL Database General Purpose - Serverless - Compute Gen5", 1 vCore, $0.521758 per vCore-hour, which is $0.000145 per vCore-second (the same unit price the serverless billing doc uses in its example). Storage: "General Purpose Data Stored" $0.115/GB-month beyond the free 32 GB (a "General Purpose Data Stored - Free" $0 meter exists for the free allowance).

Serverless cold start (auto-pause page): "The latency is generally about one minute to auto-resume and 1-10 minutes to auto-pause after the criteria for resume or pause is met. The latency for either operation can be as low as about one second." "If a serverless database is paused, the first connection attempt resumes the database and returns an error stating that the database is unavailable with error code 40613. Once the database resumes, retry the connection. Databases generally resume in less than one minute." Retry logic is required; the page links to the EF Core guidance.

EF Core: the SQL Server provider "allows Entity Framework Core to be used with Microsoft SQL Server (including Azure SQL and Azure Synapse Analytics)"; supported engines are "Microsoft SQL Server (2019 onwards), Azure SQL Database, Azure Synapse Analytics". The free tier is an ordinary General Purpose serverless database, so no provider change is needed. Use `UseAzureSql(...)` (EF Core 9+): "When using UseAzureSql ... connection resiliency is automatically set up with the appropriate settings specific for those databases"; with `UseSqlServer` call `EnableRetryOnFailure`. That covers the 40613 resume error. Locally the same code uses `UseSqlServer` against the container, or `UseAzureSql` works against both since it is the same provider with Azure defaults.

Local development: `docker pull mcr.microsoft.com/mssql/server:2025-latest` then `docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=<password>" -p 1433:1433 ... mcr.microsoft.com/mssql/server:2025-latest`. "By default, this quickstart creates a container with the Developer edition of SQL Server" (no `MSSQL_PID` needed); Developer is the free dev/test edition, not licensed for production. Requirements: at least 2 GB RAM and 2 GB disk. Important for the owner's Mac: "SQL Server container images are supported only on Linux hosts running on Intel and AMD x86-64 CPUs. Emulation or translation environments (for example, Rosetta 2, Prism, or QEMU) aren't tested or supported." On Apple silicon the supported local option is therefore Docker's x86-64 emulation at your own risk, or Azure SQL Edge / the free tier itself for dev (**the Apple-silicon workaround is a judgement call, not a Microsoft recommendation**).

## 4. The nightly job: Functions vs a timer inside the F1 app

Sources: Functions pricing https://azure.microsoft.com/en-us/pricing/details/functions/ (grants and footnotes readable, unit prices masked) with Retail API for unit prices; "Storage considerations for Azure Functions" https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations (ms.date 2026-11-09); timer trigger https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer (ms.date 2026-06-21); Consumption plan https://learn.microsoft.com/en-us/azure/azure-functions/consumption-plan (ms.date 2026-11-10); Flex Consumption https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan (ms.date 2026-11-17); WebJobs https://learn.microsoft.com/en-us/azure/app-service/webjobs-create (ms.date 2025-04-17); configure-common (Always On) as in section 2; service limits table as in section 2.

Consumption plan (Windows; Linux Consumption is retiring):
- Free grant per month per subscription: "400,000 GB-s of execution time and 1 million executions" (pricing page). Retail API confirms the tiering: "Standard Execution Time" $0 for the first 400,000 GB-s then $0.000016/GB-s; "Standard Total Executions" $0 for the first 1,000,000 then $0.20 per million ($0.000002 per 10). Billing granularity: memory rounded up to 128 MB (max 1,536 MB), time to 1 ms, minimum 100 ms per execution.
- Timeout default 5 min, max 10 min (limits table). Max memory 1.5 GB per instance. A nightly import of a few small files fits; if a run could exceed 10 minutes, Flex Consumption or splitting the work is needed.
- "The option to host function apps on Linux in a Consumption plan is retiring on 30 September 2028 ... Apps running on Windows in a Consumption plan aren't currently affected." "Support for the in-process model ended on November 10, 2026" (timer page); use the isolated worker model (.NET 10 supported).
- Storage account: "Every function app requires a storage account to operate." The account must support Blob, Queue and Table (general-purpose v2). On Windows Consumption the app code lives in an Azure Files share (`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`); deleting the account deletes the app content. Pricing page footnote: storage "is not covered by the free grant, and standard storage and networking rates apply separately". Retail API (eastus): Files v2 Standard LRS data stored $0.06/GB-month, write/list operations $0.015 per 10,000, read $0.0015 per 10,000; blob "All Other Operations" $0.004 per 10,000. For a tens-of-MB app and the host's background transactions this is cents per month (**the exact monthly transaction count generated by the host was not found on a Microsoft page; estimate**).
- Timer trigger: NCRONTAB with seconds field; nightly at 02:00 UTC is `0 0 2 * * *`; the default time zone is UTC and `WEBSITE_TIME_ZONE` is "not currently supported when running on Linux in a Flex Consumption or Consumption plan" (Windows Consumption supports it). "Timer triggers have an implicit dependency on blob storage" (singleton lock, schedule monitor). "The timer trigger doesn't retry after a function fails"; add `[FixedDelayRetry]` or your own retry. Do not set `RunOnStartup` in production. The Consumption host wakes for the schedule; the timer page documents schedule monitoring persisting occurrences so a restart does not lose the schedule, and `IsPastDue` flags a late run.

Flex Consumption (Linux only, "the recommended serverless hosting plan"):
- Free grant: "250,000 executions and 100,000 GB-s" per month, on-demand meters only, "no free grants" for always-ready instances (pricing page and Flex page). Retail API (eastus): On Demand Execution Time $0.000026/GB-s after 100,000 GB-s; On Demand Total Executions $0.40 per million after 250,000; Always Ready Baseline $0.000004/GB-s.
- Minimum billable execution 1,000 ms then 100 ms increments; instance sizes 512 MB, 2,048 MB (default), 4,096 MB. Supports timer triggers (all triggers for code-package apps; blob trigger is Event Grid source only). Supports .NET 8, 9, 10, 11 isolated.
- Storage: a blob container for the deployment package in the `AzureWebJobsStorage` account; "Flex Consumption doesn't depend on an Azure Files content share" and supports managed identity for host storage, so the function app can run with zero connection strings.
- Caveats: one app per plan; no deployment slots; "Azure Free Trial and Azure for Students subscriptions have a default regional quota of 15 cores"; `WEBSITE_TIME_ZONE` unsupported; not available in every region; no in-place migration to or from other plans.

BackgroundService or WebJob inside the F1 App Service:
- F1 has no Always On ("Always On is required for continuous WebJobs or for WebJobs that a cron expression triggers"; Always On is "available only in the Basic, Standard, and Premium pricing tiers"). After 20 minutes without requests the app is unloaded, so an in-process `BackgroundService` timer only fires if something has hit the site recently. WebJobs are supported on all plans at no extra cost, but the WebJobs page repeats: "For the scheduling to work reliably, enable the Always On feature."
- The 60 CPU-min/day quota also applies: a long import competes with request handling, and exceeding it stops the whole app with 403s until midnight UTC.
- Conclusion: on F1 the nightly job belongs in a Functions timer (Consumption on Windows, or Flex). A BackgroundService becomes viable only after moving the API to B1 (Linux $0.017/hour) with Always On. Keeping the import in its own project and calling it from a timer trigger keeps both paths open without rework.

## 5. Blob Storage

Sources: Blob pricing https://azure.microsoft.com/en-us/pricing/details/storage/blobs/ (prices masked; page states "All prices are per GB per month"); Retail API, "General Block Blob v2", SKU "Hot LRS", eastus; free account page as in section 1.

- Hot LRS data stored: $0.0208/GB-month (first 50 TB); $0.019968 next 450 TB.
- Write operations: $0.05 per 10,000. List and create container: $0.05 per 10,000. Read: $0.004 per 10,000. All other operations: $0.004 per 10,000. Index tags $0.03 per 10,000 per month.
- 12-month free allowance: the historical "5 GB LRS hot block blob + 20,000 read + 10,000 write operations" does not appear on the free-account page fetched today, and the pricing page does not mention it. **Unverified**; plan for the metered pennies instead.
- Demo scale: a few small files a night, kept for a few months: under 1 GB stored (about $0.02), a few hundred writes and reads a month (well under $0.01). A storage account itself has no fixed fee on these meters.
- The Blob drop and the Functions host storage can be one account or two; the storage-considerations page recommends a dedicated account for the host when the app does heavy storage work, and warns not to apply lifecycle policies to the host account (they can delete function keys). At this scale one account is fine; two keeps the future upgrade path clean.

## 6. Key Vault vs app settings

Sources: Key Vault pricing https://azure.microsoft.com/en-us/pricing/details/key-vault/ (page states "there is no set up fee", prices masked); Retail API eastus; "Use Key Vault references as app settings" https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references (ms.date 2026-04-09); configure-common (app settings) as in section 2.

- No free tier or free grant on the pricing page. Standard: operations $0.03 per 10,000 (Retail API "Key Vault Standard Operations 10K $0.03"); advanced key operations $0.15 per 10,000; certificate renewal request $3.00 each; secret renewal $1.00; automated key rotation $1.00 per rotation. Premium HSM RSA 2048 key $1.00 per key per month.
- What this app would spend: App Service resolves each Key Vault reference once and "refetches them every 24 hours"; any configuration change restarts the app and refetches everything. With five referenced secrets on the API and five on the Function app: about 300 operations a month, roughly $0.001. Even 10,000 operations is $0.03. Cost is effectively zero; the reason to defer Key Vault is complexity, not money.
- Key Vault references: `@Microsoft.KeyVault(SecretUri=https://<vault>.vault.azure.net/secrets/<name>)` as the app setting value; requires a managed identity with "Key Vault Secrets User" (RBAC) or Get permission; "No code changes are required." Rotation picks up the latest version within 24 hours.
- The free alternative: plain app settings and connection strings. "App settings are always encrypted when they're stored (encrypted at rest)", are passed as environment variables, and override `appsettings.json`. Combined with managed identity for Azure SQL (Entra authentication) and Storage (RBAC), the app can have no secrets at all except third-party ones (Twilio). What you give up versus Key Vault: central audit log of secret reads, versioning and rotation history, separation between who can deploy and who can read secrets (anyone with Contributor on the app can read app settings), and per-secret RBAC. Switching later is additive: create the vault, grant the identity, replace the values with references; no code change.

## 7. Application Insights

Sources: Azure Monitor pricing https://azure.microsoft.com/en-us/pricing/details/monitor/ (footnotes readable, prices masked); Retail API eastus; "Azure Monitor Logs cost calculations" https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs (ms.date 2026-09-02); OpenTelemetry sampling https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-sampling (ms.date 2026-09-11); daily cap https://learn.microsoft.com/en-us/azure/azure-monitor/logs/daily-cap (ms.date 2025-08-29); create workspace resource https://learn.microsoft.com/en-us/azure/azure-monitor/app/create-workspace-resource (ms.date 2026-08-27).

- New resources are workspace-based; "Classic Application Insights resources have been retired." Billing goes through the Log Analytics workspace.
- Free ingestion: "The first 5 GB/month per billing account in this tier are free" (Pay-As-You-Go Analytics Logs; pricing page footnote). Retail API confirms "Analytics Logs Data Ingestion" $0 for the first 5 GB then $2.30/GB (eastus). Some tables (AzureActivity, Heartbeat, Usage, Operation) are never billed.
- Retention included: 31 days for Analytics Logs, 90 days for Application Insights data (classic or workspace-based). Beyond that: $0.10/GB-month (Retail API "Analytics Logs Data Retention").
- Sampling: "The Microsoft OpenTelemetry Distro for .NET, Node.js, and Python defaults to rate-limited sampling at five traces per second for Azure Monitor export." Fixed-rate (0-1) and rate-limited options exist; the .NET distro also enables trace-based sampling for logs by default. Ingestion sampling (drop at the service) is available in Usage and estimated costs but "not recommended". Metrics are never sampled. Live Metrics has no data charge.
- Daily cap: optional, per workspace, stops billable collection for the rest of a 24-hour window at a reset hour you cannot choose; data over the cap before it kicks in is still billed; "should not be used as a primary mechanism" but is the right backstop for a demo. For workspace-based App Insights the effective cap is the lower of the workspace cap and the App Insights cap.
- Demo scale: a low-traffic API with 5 traces/second sampling produces far under 5 GB a month, so $0. A budget alert on the subscription and a 1 GB/day workspace cap are free guardrails.

## 8. CI/CD

Sources: GitHub Actions billing https://docs.github.com/en/billing/concepts/product-billing/github-actions and https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions (no dates on page; read 2026-11-30); GitHub OIDC in Azure https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure; GitHub OIDC concepts https://docs.github.com/en/actions/concepts/security/openid-connect; Azure Login with OIDC https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect (ms.date 2024-07-01); Entra federated credential https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust (ms.date 2024-12-13); Azure DevOps parallel jobs https://learn.microsoft.com/en-us/azure/devops/pipelines/licensing/concurrent-jobs (ms.date 2026-06-19); Azure DevOps pricing https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/.

GitHub Actions for a public repo:
- "Standard GitHub-hosted runners in public repositories and self-hosted runners are free"; this usage "does not reduce the included compute usage". Larger runners are billed even on public repos.
- Private-repo included usage on the Free plan is now "$12 USD of included compute usage per month", 500 MB artifact storage, 10 GB cache per repo; GitHub says included usage "is expressed as a monetary amount, not a fixed number of minutes". At the Linux 2-core rate ($0.006/min) that equals 2,000 minutes, but that is arithmetic, not a GitHub figure. Rates: Linux 2-core $0.006/min, Linux arm64 2-core $0.005, Windows 2-core $0.010, macOS $0.062.
- attend-service is public, so CI and deploy minutes are $0 regardless.

OIDC from GitHub to Azure (no stored secret):
- Create either a Microsoft Entra app registration with a service principal, or a user-assigned managed identity; assign it an RBAC role (for example Website Contributor on the resource group); add a federated identity credential: issuer `https://token.actions.githubusercontent.com`, audience `api://AzureADTokenExchange`, subject one of `repo:<org>/<repo>:environment:<name>`, `repo:<org>/<repo>:ref:refs/heads/<branch>`, `repo:<org>/<repo>:ref:refs/tags/<tag>`, or `repo:<org>/<repo>:pull_request`. Subject must match exactly; no wildcards; max 20 federated credentials per app or identity.
- GitHub side: store `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` (Microsoft recommends GitHub secrets, and environment secrets for public repos so a job cannot read them before a required reviewer approves), set `permissions: id-token: write`, and use `azure/login@v2` with `client-id`, `tenant-id`, `subscription-id`. The sample workflow has no client secret input; the GitHub page describes OIDC as working "without needing to store the Azure credentials as long-lived GitHub secrets".
- GitHub note: repositories created after 2026-07-15 use an "immutable default subject format that includes owner and repository IDs"; attend-service predates that, so the formats above apply unless the repo opts in. (The App Service portal "Deployment Center" GitHub Actions option now also creates a user-assigned identity with federated credentials for you, per the quickstart note.)

Azure DevOps:
- "Public projects in Azure DevOps are retired. Starting in 2027, existing public projects convert to private." New public projects cannot be created, so the old "10 free parallel jobs for public projects" grant is gone for a new org.
- Private projects: "one free job that runs for up to 60 minutes each time, with a monthly limit of 1,800 minutes (30 hours)" on Microsoft-hosted agents, plus one free self-hosted parallel job with no time limit. "To receive the free grant of parallel jobs, link your Azure DevOps organization to a valid Azure subscription" via billing setup; the grant then applies automatically. The former request form is not mentioned on the current page; the old 2-3 business day process no longer appears (**the form's removal is inferred from its absence on the page**).
- Extra Microsoft-hosted parallel job $40/month, extra self-hosted $15/month, first 5 Basic users free then $6/user/month (pricing page). Max 25 hosted parallel jobs for new orgs.
- Verdict: GitHub Actions on the public repo is simpler and strictly cheaper for this project; Azure DevOps adds a billing link to the Azure subscription for its free grant.

## 9. One-table estimate

See "Cost table at demo scale" above. Summary of the lines that are not $0: the Functions host storage account (cents), the Blob drop (cents), and Key Vault if adopted (under a cent). Everything else sits inside an always-free grant, so the estimate is the same in month 2, month 12, and month 13. During the first 30 days the pennies come out of the $200 credit and nothing is billed to the card. If the owner does not upgrade on day 30 the subscription is disabled and the stack stops; it does not keep running on the free tiers until the upgrade is done.

Addable-later items and their first paid step: App Service B1 Linux ($0.017/hour, about $12.41/month; brings Always On, custom-domain TLS, 64-bit, slots at Standard); Static Web Apps Standard ($9/app/month; brings linked App Service API, SLA, custom auth); Azure SQL `BillOverUsage` ($0.521758/vCore-hour and $0.115/GB-month beyond the grant); Flex Consumption always-ready instances ($0.000004/GB-s baseline); Log Analytics ingestion above 5 GB ($2.30/GB). None of these requires rework of the free-tier design; they are SKU or setting changes on the same resources.

## Open questions

1. Is the 12-month "Blob Storage 5 GB / 20,000 reads / 10,000 writes" allowance still part of the free account? It is absent from the free-account page as rendered today; the "See all free services" list did not render to a non-browser fetch. Check in the portal's "Free services for 12 months" table after sign-up. Low impact: the metered cost is cents.
2. Exact minimum vCores and minimum memory for the free tier's default 2-vCore serverless configuration, which sets the per-second burn while online (the 0.7 vCore/s floor above is from the doc's 4-vCore example). Check the database's "Compute + storage" blade after creation and the `app_cpu_billed` metric after the first day.
3. How long a disabled, never-upgraded free subscription keeps its data before deletion. Not verified on a Microsoft page today.
4. Outbound data transfer pricing and any free monthly egress allowance. Not fetched; negligible at demo scale.
5. Whether a brand-new free-trial subscription has regional quota for Linux F1 and for Flex Consumption (the Flex page states a 15-core regional quota for Free Trial subscriptions; F1 quota was not checked). Verify on first deployment.
6. Static Web Apps managed functions runtime list (the page is dated 2022 and lists .NET 6/7/8); irrelevant if the React app calls the F1 API directly with CORS.
7. Apple-silicon local SQL Server: the Docker quickstart says emulation is unsupported. Decide between x86-64 emulation (unsupported), Azure SQL Edge, or developing against a second free-tier database in Azure.

## Sources

Azure account and billing
- https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account (free account offer, sign-up requirements, 12-month and always-free lists, FAQ) read 2026-11-30
- https://azure.microsoft.com/en-us/free/ (same page) read 2026-11-30
- https://azure.microsoft.com/en-us/pricing/free-services (list did not render to fetch) read 2026-11-30
- https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/avoid-charges-free-account ms.date 2026-03-03
- https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/spending-limit ms.date 2026-04-29
- https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/upgrade-azure-subscription ms.date 2026-06-25
- https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/check-free-service-usage ms.date 2026-06-15
- https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets ms.date 2025-06-26
- https://prices.azure.com/api/retail/prices (Azure Retail Prices API, api-version 2023-01-01-preview, filters on serviceName/productName/skuName, armRegionName eastus or eastus2 as noted) queried 2026-11-30

App Service and Static Web Apps
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits read 2026-11-30
- https://azure.microsoft.com/en-us/pricing/details/app-service/windows/ read 2026-11-30 (prices masked)
- https://azure.microsoft.com/en-us/pricing/details/app-service/linux/ read 2026-11-30 (prices masked)
- https://learn.microsoft.com/en-us/azure/app-service/configure-common ms.date 2026-11-06
- https://learn.microsoft.com/en-us/azure/app-service/web-sites-monitor ms.date 2025-03-31
- https://learn.microsoft.com/en-us/azure/app-service/webjobs-create ms.date 2025-04-17
- https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore ms.date 2025-12-15
- https://learn.microsoft.com/en-us/azure/app-service/language-support-policy ms.date 2026-02-12
- https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core read 2026-11-30
- https://learn.microsoft.com/en-us/azure/static-web-apps/plans ms.date 2025-01-28
- https://learn.microsoft.com/en-us/azure/static-web-apps/quotas ms.date 2024-05-30
- https://learn.microsoft.com/en-us/azure/static-web-apps/apis-overview ms.date 2024-10-02
- https://learn.microsoft.com/en-us/azure/static-web-apps/apis-functions ms.date 2022-06-14

SQL
- https://learn.microsoft.com/en-us/azure/azure-sql/database/free-tier ms.date 2026-10-30
- https://learn.microsoft.com/en-us/azure/azure-sql/database/free-tier-faq ms.date 2026-10-30
- https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview ms.date 2026-09-14
- https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-auto-pause-resume ms.date 2026-09-15
- https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-billing ms.date 2026-07-28
- https://learn.microsoft.com/en-us/sql/linux/install-upgrade/quickstart-install-docker ms.date 2026-05-07
- https://learn.microsoft.com/en-us/ef/core/providers/sql-server/ ms.date 2026-06-09

Functions
- https://azure.microsoft.com/en-us/pricing/details/functions/ read 2026-11-30 (grants readable, prices masked)
- https://learn.microsoft.com/en-us/azure/azure-functions/consumption-plan ms.date 2026-11-10
- https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan ms.date 2026-11-17
- https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations ms.date 2026-11-09
- https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer ms.date 2026-06-21

Storage, Key Vault, Monitor
- https://azure.microsoft.com/en-us/pricing/details/storage/blobs/ read 2026-11-30 (prices masked)
- https://azure.microsoft.com/en-us/pricing/details/key-vault/ read 2026-11-30 (prices masked)
- https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references ms.date 2026-04-09
- https://azure.microsoft.com/en-us/pricing/details/monitor/ read 2026-11-30 (footnotes readable, prices masked)
- https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs ms.date 2026-09-02
- https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-sampling ms.date 2026-09-11
- https://learn.microsoft.com/en-us/azure/azure-monitor/logs/daily-cap ms.date 2025-08-29
- https://learn.microsoft.com/en-us/azure/azure-monitor/app/create-workspace-resource ms.date 2026-08-27

CI/CD
- https://docs.github.com/en/billing/concepts/product-billing/github-actions read 2026-11-30
- https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions read 2026-11-30
- https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure read 2026-11-30
- https://docs.github.com/en/actions/concepts/security/openid-connect read 2026-11-30
- https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect ms.date 2024-07-01
- https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust ms.date 2024-12-13
- https://learn.microsoft.com/en-us/azure/devops/pipelines/licensing/concurrent-jobs ms.date 2026-06-19
- https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/ read 2026-11-30
