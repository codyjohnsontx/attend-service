# Entra ID, outside visitors, and Power Automate licensing for attend-service

Research for GitHub issue #9. Date read: 2026-11-30. All prices USD, list prices for the US commercial cloud as shown on the Microsoft page cited. Everything below was read on a Microsoft page (learn.microsoft.com, microsoft.com, azure.microsoft.com, or the Azure Retail Prices API) on 2026-11-30 unless marked **unverified**.

## One-paragraph answer

Staff sign-in costs nothing: the free Azure account's workforce tenant is Microsoft Entra ID Free, which includes app registrations, app roles, groups, user-to-app assignment and security defaults (tenant-wide MFA) at $0; the only Entra line that would ever need P1 ($7/user/month) is group-based app assignment or custom Conditional Access, neither of which this project needs. A recruiter can get in three ways, all $0 at this scale: a B2B guest in the workforce tenant (invited or self-service sign-up, signs in with an emailed one-time passcode, Google or a Microsoft account; first 50,000 monthly active guests are free), an External ID external tenant (separate CIAM tenant with branded self-service sign-up; also free to 50,000 MAU but it is a second tenant and a second token issuer), or an API-issued demo session with no Entra involvement at all. The warranty-approval flow is where the one real cost line sits: in Power Automate the "When an HTTP request is received" trigger, the HTTP action, SQL Server, Azure Blob Storage and Dataverse are all Premium, so a flow that is started by the API and calls back into it cannot run on the Free plan or on Microsoft 365-seeded rights. Approvals, Office 365 Outlook, Teams and SharePoint are Standard, but the Office 365 ones need a Microsoft 365 mailbox/licence the tenant does not have. The cheapest ways to run the flow for real are the 90-day Power Automate trial ($0, then stops), Power Platform pay-as-you-go at $0.60 per premium flow run billed to the Azure subscription (no licence commitment; a handful of demo runs a month is a few dollars), or Power Automate Premium at $15/user/month for the one flow owner. The Developer Plan is no longer a path (sign-up stopped creating environments on 2026-11-15; unmanaged dev environments are suspended 2026-12-15). Azure Logic Apps Consumption is the premium-free stand-in: Request trigger and HTTP action are built-in, the first 4,000 actions are free and the rest cost $0.000025 each, but Logic Apps has no Approvals connector, so a human approval there is an email with options (needs a mailbox), a Teams adaptive card (needs Teams), or a plain approve/reject link back into the API.

## Cost table (per month)

| Line | Option | Expected cost | Non-zero trigger / notes |
| --- | --- | --- | --- |
| (a) Staff sign-in | Entra ID Free (workforce tenant from the Azure free account) | $0 | Included with the Azure subscription. 50,000-object quota, 250 objects per non-admin user. [1][2] |
| (a) Staff sign-in | Security defaults (MFA for all, legacy auth blocked) | $0 | "Required licenses: None". [3] |
| (a) Staff sign-in | App registration, app roles, user-to-app assignment | $0 | Needs only an Azure account with an active subscription. [4][5] |
| (a) Staff sign-in | Group-based app assignment or Conditional Access | $7.00/user/month (Entra ID P1, paid yearly) | Only if wanted. P2 is $10.00. [2][5][3] |
| (b) Visitor | B2B guest in the workforce tenant (invite or self-service sign-up; email OTP, Google, MSA) | $0 | Free to 50,000 MAU/month across linked tenants; beyond that the Retail Prices API shows $0.03 per MAU ("Basic") - the public pricing page did not render a figure for me (see unverified). Tenant must be linked to the Azure subscription for billing. Invitation cap for tenants without paid licences: 10/day in the first 30 days, then 100/day. [6][7][8][1] |
| (b) Visitor | External ID external tenant (CIAM, self-service sign-up, social IdPs) | $0 | Same 50,000 free MAU. Requires an Azure subscription and the Tenant Creator role; it is a second, separate tenant. SMS MFA add-on $0.03 to $0.35 per transaction if enabled. [6][9][10][8] |
| (b) Visitor | In-app demo account issued by the API | $0 | No Microsoft product involved; nothing to license. Not a Microsoft-documented pattern. |
| (c) Approval flow | Power Automate, Free plan or Microsoft 365-seeded rights, premium connectors | Not possible | Request trigger, HTTP, SQL Server, Azure Blob, Dataverse are Premium. [11][12][13][14][15][16] |
| (c) Approval flow | Power Automate 90-day trial (self-provisioned) | $0 for 90 days | Premium connectors included; expires. Admin-managed trials are 30 days, extendable once. [17] |
| (c) Approval flow | Power Automate pay-as-you-go (premium cloud flow runs) | $0.60 per run | Billed to the Azure subscription via a billing policy; standard-only flows are not charged; test runs in the designer and resubmits are not charged; meter is in preview. Example: 10 demo runs = $6.00. [18] |
| (c) Approval flow | Power Automate Premium (per user) | $15.00/user/month, paid yearly | Only the flow owner needs it for an automated flow; includes 250 MB Dataverse DB. [19][11] |
| (c) Approval flow | Power Automate Process (per flow / bot) | $150.00/bot/month, paid yearly | 250,000 actions/day; licenses the flow regardless of who runs it. Overkill here. [19][20] |
| (c) Approval flow | Power Apps Developer Plan | $0 but closed | Sign-up no longer creates an environment since 2026-11-15; unmanaged dev environments suspended 2026-12-15, deleted 2027-01-15. [21][22] |
| (c) Approval flow | Microsoft 365 Business Basic (mailbox + Teams + SharePoint + seeded Power Automate standard connectors) | about $7.00/user/month, paid yearly (**unverified**, see below) | Gives the human channel (Outlook/Teams approvals) but still no premium connectors. [23][24] |
| (c) Approval flow | Azure Logic Apps Consumption (Request trigger + HTTP action, built-in) | $0 for the first 4,000 actions; then $0.000025 per built-in action, $0.000125 per Standard connector call, $0.001 per Enterprise connector call, $0.12 per GB-month run history | Free-grant period not stated on the page (see unverified). No Approvals connector in Logic Apps. [25][26][27][28] |
| (c) Approval flow | Microsoft 365 Developer Program E5 sandbox | Not available to an individual | Requires Visual Studio Professional/Enterprise standard subscription, ISV Success / partner program, or Premier/Unified Support. [29][30] |

## 1. Entra ID (workforce) Free tier

Facts, with sources:

- Entra ID Free is "a free cloud-based identity management service included with your Microsoft 365 or Azure subscription" and requires a "Microsoft Azure subscription". P1 is $7.00 per user/month, P2 is $10.00 per user/month, Entra Suite $12.00, all "Annual subscription - auto renews". [2]
- Object quota: "By default, a maximum of 50,000 Microsoft Entra resources can be created in a single tenant by users of the Microsoft Entra ID Free edition. If you have at least one verified domain, the default ... quota ... is extended to 300,000." New tenants have a temporary 600-object limit for the first two days. "Resource limitations apply to all directory objects ... including users, groups, applications, and service principals." "A non-admin user can create no more than 250 Microsoft Entra resources" (admins are not capped except by the tenant quota). [1]
- App roles: a default maximum of 700 permission definitions per application (app roles plus scopes); a principal can hold at most 1,500 app role assignments. No licence requirement is stated. [1]
- Groups: a non-admin user can create at most 250 groups; admins unlimited up to the object limit. A user in more than 2,048 groups may be blocked. [1]
- App registration prerequisites: "An Azure account that has an active subscription" and at least the Application Developer role. No paid licence. [4]
- Assigning individual users (with an app role) to an enterprise app needs only the Cloud Application Administrator (or similar) role. "Group-based assignment requires Microsoft Entra ID P1 or P2 edition." [5]
- Security defaults: intended for "Organizations using the free tier of Microsoft Entra ID licensing"; "Required licenses: None" versus "At least Microsoft Entra ID P1" for Conditional Access. They enforce MFA registration for all users, MFA for admins, MFA "when necessary" for users, block legacy auth, block device code flow (all new tenants from 2026-07-01), and require MFA for Azure portal/CLI access. "Any B2B guest users ... that access your directory are treated the same as your organization's users." Enabled by default on new tenants with a 24-hour grace period. [3]
- Conditional Access policy cap is 240 per tenant (P1 feature). [1]

What this means: staff sign-in with Entra Free, app roles for "service manager" / "technician", and security defaults is a $0 line. Nothing in the project needs P1 unless you want group-based role assignment or a tailored Conditional Access policy.

## 2. Outside visitors

### 2a. B2B guest in the workforce tenant

- B2B collaboration is part of External ID and runs inside the workforce tenant: "A simple invitation and redemption process lets partners use their own credentials ... You can also enable self-service sign-up user flows to let guests sign up for apps or resources themselves." Guests become user objects with UserType Guest and #EXT# in the UPN. [7]
- Identities accepted: Microsoft Entra accounts, Microsoft accounts, Google and Facebook federation, and email one-time passcode as the fallback. "The email one-time passcode feature is now turned on by default for all new tenants." [7][31]
- Self-service sign-up user flows can be attached to your own registered apps ("User flows can't be used for Microsoft apps, like SharePoint or Teams") and can offer email OTP, Google, Facebook or Entra accounts, and collect attributes. [32]
- Billing: MAU model, "the count of unique external users who authenticate to your tenants within a calendar month ... combine MAUs from all workforce and external tenants that are linked to a subscription." Applies to users with UserType Guest. "External ID requires an Azure subscription for billing" and the workforce tenant must be linked to a subscription. [6] The Entra pricing page: free "up to the first 50,000 monthly active usages (MAUs)". [2] The External ID pricing page: "The Microsoft Entra External ID Basic tier includes the first 50,000 Monthly Active Users (MAU) at no cost" and Microsoft "reserves the right to enforce the 50K MAU free limit for B2B collaboration" with 12 months notice. [8]
- Over 50,000 MAU: the Azure Retail Prices API returns `Microsoft Entra External ID | Basic Monthly Active Users | 0.03 per 1/Month, tierMinimumUnits 50000` and a `Core` meter at $0.01625 above 50,000. The HTML pricing page did not render these numbers for me, so treat the per-MAU figure as read from the API, not the page. [10]
- Invitation rate limits for "tenants without paid licenses": 10 invitations/day for tenants up to 30 days old, then 100/day. [1]
- Recruiter experience (invited guest, no Microsoft account): clicks the link or the invitation email; "a message in the browser indicates that a code will be sent to the guest user's email address. The guest user selects Send code", retrieves the passcode from email, enters it, accepts the consent screen, and is in. Codes are valid 30 minutes; sessions 24 hours. They sign in at the tenant-specific endpoint (`...?tenantId=<id>`) or choose "Sign in to an organization" on the common endpoint. [31] For an uninvited recruiter the app would need a self-service sign-up user flow, which adds a "Request an account" style step before the same OTP/Google sign-in. [32]
- Cost: $0 at any plausible demo volume. Security defaults apply to guests too (MFA registration), which is friction worth knowing about. [3]

### 2b. External ID external tenant (CIAM)

- "With External ID, you create a distinct tenant that follows the standard Microsoft Entra tenant model but is configured for external scenarios." It holds its own directory, app registrations, user flows, and sign-in methods: "username and password, one-time passcode, and Google, Facebook, Apple, Microsoft Entra ID, or custom OIDC identities." Self-service account management is built in. [9]
- Prerequisites to create one: "An Azure subscription" and an account with the Tenant Creator role scoped to the subscription. Creation is from Entra admin center > Manage tenants > Create > External; "The tenant creation process can take up to 30 minutes." [33] The external tenant must be linked to a subscription owned by a workforce tenant. [6]
- "SSO to Microsoft 365 or to other Microsoft SaaS apps isn't supported" from an external tenant; branding defaults are neutral (no Microsoft branding). [34]
- Pricing: same MAU model, "The Microsoft Entra External ID core offering is free for the first 50,000 MAU." Add-ons have no free tier. SMS is second-factor only and costs extra. [35][10]
- No free trial without an Azure subscription is documented on the quickstart or FAQ pages I read; the FAQ points straight to creating an external tenant. [33][35]
- Recruiter experience: a branded sign-up/sign-in page for the app; they type an email, get a one-time passcode (or set a password, or pick Google/Facebook/Apple if federated), optionally fill attributes, and land in the app with a local account in the external tenant. [9]
- Design cost for this project: the API would validate tokens from two authorities (workforce tenant for staff, external tenant for visitors). Entirely doable in ASP.NET Core with two JWT bearer schemes, but it is a second tenant to administer.

### 2c. In-app demo account issued by the API

No Microsoft product, so nothing to verify on a Microsoft page. The API would mint its own short-lived session or JWT for a "demo" role against sandboxed data. The recruiter clicks "Try the demo" and is in; no email, no MFA, no tenant. This keeps Entra for real staff and keeps the demo path independent of Entra quotas, security defaults MFA prompts, and invitation rate limits. It is the only option with zero identity friction, at the cost of not exercising Entra for the visitor.

## 3. Power Automate licensing as of 2026-11-30

### Plans

| Plan | Price | What it includes |
| --- | --- | --- |
| Free | $0 | "Using basic Power Automate capabilities is included at no cost for work or school accounts in a Microsoft Entra tenant. The Power Automate Free license includes creating and running cloud flows (without sharing), as well as authoring and running desktop flows locally (attended). Connector usage is limited to standard connectors only." 6,000 actions/day. [11][17] |
| Microsoft 365-seeded ("Power Automate Basic") | included in M365/O365 plans (Appendix B: Office 365 E1/E3/E5/F3, M365 Business Basic/Standard/Premium, M365 E3/E5/F3) | Standard connectors, 6,000 actions/day. "Premium connectors: Not included", "Custom connectors: Not included", no on-prem gateway, no business process flows. Intended to "customize and extend Microsoft 365/Office 365 for productivity scenarios". [17][24] |
| Trial (self-provisioned) | $0, 90 days | Same as Premium except AI Builder credits and storage; also includes unattended RPA. Admin-managed trials: 30 days, extendable once. [17] |
| Developer Plan | $0 | See point 3d below; effectively closed to new sign-ups since 2026-11-15. [21][22] |
| Premium (per user) | $15.00/user/month, paid yearly | Standard, premium and custom connectors; 40,000 actions/day; 250 MB Dataverse DB and 2 GB file per licence; attended RPA; process mining; managed environments. [19][11] |
| Process (per flow or bot) | $150.00/bot/month, paid yearly | Premium and custom connectors for the licensed flow regardless of who runs it; 250,000 actions/day; flow must be in a solution. Hosted Process $215.00. The old per-flow plan was removed from the price list 2024-02-01. [19][11][20] |
| Pay-as-you-go | $0.60 per premium cloud flow run; $3.00 per unattended desktop run | Needs an Azure subscription linked to the environment through a billing policy. "Flows with standard connectors are excluded from charges." No charge for designer test runs or resubmitted failed runs. Dataverse: first 1 GB DB and 1 GB file free per environment, then $48/GB DB, $2.40/GB file. Power Platform requests meter "isn't available yet". Meter is labelled preview. [18] |

The pricing page notes "Prices shown are for marketing purposes only". [19] The licensing guide (November 2026 edition) shows the same $15/user and $150/bot figures, "*Billed annually". [24]

### Connector tiers (Power Automate column of each connector reference page)

| Connector | Power Automate | Logic Apps | Source |
| --- | --- | --- | --- |
| Request ("When an HTTP request is received") | Premium (built-in trigger, not on the Standard list; a Microsoft Learn tutorial: "The Request trigger is now PREMIUM and will therefore require additional licensing") | Built-in, free tier | [12][26] |
| HTTP action | Premium (built-in; not on the Standard list; "HTTP with Microsoft Entra ID" reference page shows Power Automate: Premium, Logic Apps: Standard) | Built-in, free tier | [13][12][26] |
| Approvals | Standard (Power Automate, Power Apps, Copilot Studio). No Logic Apps row. | Not available | [36] |
| Office 365 Outlook | Standard | Standard | [37] |
| Microsoft Teams | Standard | Standard | [38] |
| SQL Server | Premium | Standard | [14] |
| Azure Blob Storage | Premium | Standard | [15] |
| SharePoint | Standard | Standard | [39] |
| Microsoft Dataverse | Premium (Power Automate, Power Apps, Copilot Studio). No Logic Apps row. | Not available | [16] |

Note on the Standard list's legend: a Premium badge means "a Premium connector for Power Automate and Power Apps or a Standard connector for Azure Logic Apps." [12]

### 3a. Can a flow be triggered from, and call back to, an Azure API with no premium licence?

No, not with Power Automate connectors alone. Both directions that touch an arbitrary HTTPS endpoint (Request trigger inbound, HTTP action outbound) are Premium, and the data-store side doors (SQL Server, Azure Blob, Dataverse) are Premium too. [12][13][14][15][16] What is Standard and could carry a signal:

- Trigger side: RSS (Standard, Logic Apps and Power Automate) can poll a feed the API publishes. Office 365 Outlook "When a new email arrives", SharePoint list triggers and Microsoft Forms are Standard but need a Microsoft 365 licence (the Outlook connector requires "access to an Office 365 mailbox that has the REST API enabled"). Gmail and Outlook.com are Standard and work with consumer mailboxes. [12][37]
- Callback side: there is no Standard connector that posts to an arbitrary HTTPS endpoint. The API would have to read the decision from somewhere a Standard connector can write: a mailbox (Office 365 Outlook or Outlook.com or Gmail "Send email"), a SharePoint list, or a Planner/Excel item, all of which need an M365 licence or a consumer mailbox and Graph/IMAP polling in the API. [12]
- Approvals itself is Standard and the Free licence qualifies: "Because the approvals connector is a standard connector, any license that grants access to Power Automate and the ability to use standard connectors is sufficient to create approval flows." [40]

Conclusion: a real Power Automate flow with the natural Request trigger + Approvals + HTTP callback design is a premium flow. Cheapest standing cost for a few runs a month is pay-as-you-go at $0.60/run; for development, the 90-day trial. Azure Logic Apps is the premium-free stand-in for the HTTP plumbing (point 5), and the Standard-tier Office 365 Outlook / Teams connectors exist on both platforms, so the "human approver" step can later be moved into Power Automate Approvals without rework of the API contract.

### 3b. Who needs the licence

- "Automated and scheduled flows always run in the context of the flow owner ... If an automated or scheduled flow uses a premium connector, only the owner needs to have" the licence; instant (button/Power Apps) flows need every runner licensed, or a Process licence on the flow. [11]
- Approvers only need to be able to open the approval: "they can respond directly from an Outlook email, a Microsoft Teams adaptive card, or the Power Automate action center if they have a Power Automate license or an Office 365 or a Dynamics 365 license with built-in Power Automate capabilities." [40] The Free licence is "any license that grants access to Power Automate". [40]
- Guest approvers: "A guest user can be assigned an approval, receive an approval email, and be routed to the Approvals page in the guest tenant to approve or reject", but they must have accepted the B2B invitation and have a Power Automate licence in either tenant; "actionable approval mails in Outlook aren't supported for guest users". [41]

### 3c. Does Approvals require Dataverse?

Yes. Prerequisites: "A Microsoft Dataverse database" and "A valid license to create flows." "When you create approval flows, they're saved in Dataverse ... If you're using the default environment, you don't need to provision the Dataverse database. If you create approval flows, the Dataverse database is created for you automatically in the default environment." In a non-default environment the first approval flow runner must be an environment admin. [40] The licensing FAQ adds that the default environment "gets a Dataverse database by default" and that creating a new environment needs 1 GB of tenant Dataverse capacity; "The first subscription of Power Apps, Power Automate, ... adds a one-time default capacity limit of 10 GB for the tenant." Whether a tenant with only Free licences receives any default Dataverse capacity is not stated on the pages read (**unverified**). [11]

### 3d. Developer Plan

- "Anyone with a work or school email address backed by Microsoft Entra ID can sign up" and "No, you currently can't sign up with a personal account." The plan included premium connectors, custom connectors, Dataverse, 750 flow runs/month and a 2 GB database, for development and test only. [21]
- Deprecation: "Starting November 15, 2026, signing up for the Developer Plan no longer creates a developer environment, and you can't create new unmanaged developer environments." "Existing unmanaged developer environments are suspended" from 2026-12-15 and deleted from 2027-01-15. The developer environment type survives only as a managed developer environment, one per user, and "Users need a premium license to run assets in a managed developer environment because Managed Environments use rights aren't included in the Developer Plan." Microsoft's suggested alternative: "If you only need to try premium capabilities, use a standard trial environment." [21][22]
- Net: for a new project started today the Developer Plan is not a usable $0 premium path.

## 4. Microsoft 365 Developer Program E5 sandbox

- Eligibility (FAQ, ms.date 2026-09-04): (1) "an eligible Visual Studio Professional or Enterprise standard subscription"; (2) companies in the ISV Success Program or eligible tiers of the Microsoft AI Cloud Partner Program; (3) Premier or Unified Support customers via their Microsoft contact. Monthly-cloud Visual Studio subscriptions, Test Professional and MSDN Platforms are "Not available". Dev Essentials is not listed. There is no path for an individual with only a personal or free Azure account. [29][30]
- "Does my existing Microsoft 365 enterprise subscription include a Developer Program sandbox? No." [29]
- What it includes when eligible: E5 developer subscription with 25 user licences, instant sandbox "pre-provisioned with Microsoft Teams, SharePoint, Outlook, and Office; 24 test users plus one admin", Exchange Online Plan 2, Teams, SharePoint Plan 2, Power BI Pro, PowerApps for Office 365 Plan 3, "Flow for Office 365", Entra ID P1. Power Automate rights are the seeded ones: standard connectors, 2,000 requests/day, and "Access to premium connectors" is explicitly "not included" except in Dataverse for Teams environments. [29]
- Lifecycle: "Your subscription is good for up to 90 days", renewable while eligibility holds; "Microsoft may require tenants to be recreated every 90 days." A billing account must be linked during setup but "Your Microsoft 365 E5 developer sandbox remains free of charge." A Visual Studio activation "requires a new tenant". [29][30]
- Net: not available to this project's owner as an individual, and even when available it does not grant premium connectors.

## 5. Azure Logic Apps Consumption as the fallback

- Model: "The Consumption model includes an initial number of free built-in operations, per Azure subscription ... Above this number, metering applies to each execution." "The HTTP trigger and Request trigger are built-in triggers. The HTTP action and Response action are built-in actions." Managed connectors bill per execution at Standard or Enterprise rates; custom connectors at Standard rates. Loop iterations and retries each count. [25]
- Free grant: the pricing page shows "Actions: First 4,000 actions free - Included". Neither that page nor the Learn pricing article states the period (per month is the common reading); **unverified**. [27][25]
- Rates (Azure Retail Prices API, East US, 2026-11-30; the HTML pricing page renders "$-" without JavaScript): Consumption Built-in Actions $0.000025 per execution (first tier $0), Consumption Standard Connector Actions $0.000125 per call, Consumption Enterprise Connector Actions $0.001 per call, Consumption Data Retention $0.12 per GB/month. Standard (single-tenant) plan: vCPU $0.1997/hour, memory $0.0143/GiB-hour, i.e. about $175/month for WS1, so not a free-tier option. [28][25]
- Approvals in Logic Apps: the Approvals connector page lists only Copilot Studio, Power Apps and Power Automate; there is no Logic Apps entry, and Logic Apps is absent from the Dataverse connector page too. [36][16] The human-in-the-loop alternatives on Logic Apps are the Office 365 Outlook connector's "Send approval email" and "Send email with options" actions (Standard tier in Logic Apps, $0.000125 per call, requires an Office 365 mailbox) and the Microsoft Teams connector (Standard in Logic Apps, requires Teams). [37][38] Or the workflow can email/notify through any channel and expose approve/reject links that call back into the API, keeping everything built-in.
- Azure free account: "$200 Azure credit ... for the first 30 days and a limited quantity of free services for 12 months"; usage beyond free quantities is billed at pay-as-you-go. I could not read the always-free services list (page is script-rendered), so whether Logic Apps appears on it is **unverified**. [42]
- Example monthly cost for a demo: 20 approvals x about 8 built-in actions each = 160 actions, inside the 4,000 free grant; even at 10,000 actions the bill is $0.25 plus negligible retention.

## 6. Recommended reading of the cost lines for this project

- Staff sign-in: $0 (Entra ID Free, security defaults, app roles with user assignment).
- Visitor: $0 whichever option; in-app demo account has the least friction, B2B guest with email OTP is the free path that keeps Entra in the loop, External ID external tenant is the free path that exercises CIAM but costs a second tenant and a second issuer.
- Approval flow with real Power Automate and a callback into the API: $0 for 90 days on a trial, then either pay-as-you-go at $0.60 per premium run (a few dollars a month at demo volume, billed to the Azure subscription) or Premium at $15/month for the owner. Add later without rework: the API contract (POST to a webhook URL, receive a callback) is identical for Logic Apps Request/HTTP and Power Automate Request/HTTP.
- Approval flow with no licence at all: Logic Apps Consumption, built-in Request trigger and HTTP action, inside the 4,000 free actions. Human approver via approve/reject links, or via Office 365 Outlook / Teams connectors if an M365 licence is ever added.
- A Microsoft 365 Business Basic seat (about $7/user/month, **unverified** on a page I could load) would add a real mailbox and Teams for actionable approval emails and adaptive cards, but does not unlock premium connectors.

## Open questions

1. Period of the Logic Apps Consumption "First 4,000 actions free" grant (per month is the common reading; not stated on the pages read).
2. Exact per-MAU price above 50,000 for B2B guests and external tenants on the public pricing page (the Retail Prices API gives $0.03 "Basic" and $0.01625 "Core"; the page itself did not render).
3. Current list price of Microsoft 365 Business Basic (search snippet of the Microsoft page says $7.00/user/month paid yearly, $8.40 monthly; the page timed out or returned a script shell on every direct fetch).
4. Whether a tenant with only Power Automate Free licences gets default Dataverse capacity so Approvals can auto-provision Dataverse in the default environment.
5. Whether Logic Apps appears on the Azure always-free services list (page is script-rendered).
6. Whether the Power Automate pay-as-you-go flow-run meter leaves preview before the project ships; pricing "subject to change" applies to the hosted RPA meter, not the $0.60 cloud meter, but the whole section is labelled preview.
7. Power Automate Free with a personal account: the licence deep-dive says a non-business account can "Try free", while the Power Apps sign-up FAQ says personal addresses are rejected; irrelevant for this project (the tenant has a work account) but the two Microsoft pages disagree.

## Sources (all read 2026-11-30)

1. Entra ID service limits and restrictions: https://learn.microsoft.com/en-us/entra/identity/users/directory-service-limits-restrictions
2. Microsoft Entra pricing: https://www.microsoft.com/en-us/security/business/microsoft-entra-pricing
3. Security defaults: https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults
4. Register an application: https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app
5. Assign users and groups to an application: https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal
6. External ID billing model: https://learn.microsoft.com/en-us/entra/external-id/external-identities-pricing
7. What is B2B collaboration: https://learn.microsoft.com/en-us/entra/external-id/what-is-b2b
8. Microsoft Entra External ID pricing page: https://www.microsoft.com/en-us/security/pricing/microsoft-entra-external-id/
9. External tenant (CIAM) overview: https://learn.microsoft.com/en-us/entra/external-id/customers/overview-customers-ciam
10. Azure Retail Prices API, Microsoft Entra External ID meters: https://prices.azure.com/api/retail/prices?$filter=contains(productName,'External ID')
11. Power Automate licensing FAQ: https://learn.microsoft.com/en-us/power-platform/admin/power-automate-licensing/faqs
12. List of Standard tier connectors (legend and list): https://learn.microsoft.com/en-us/connectors/connector-reference/connector-reference-standard-connectors
13. HTTP with Microsoft Entra ID connector reference: https://learn.microsoft.com/en-us/connectors/webcontents/
14. SQL Server connector reference: https://learn.microsoft.com/en-us/connectors/sql/
15. Azure Blob Storage connector reference: https://learn.microsoft.com/en-us/connectors/azureblob/
16. Microsoft Dataverse connector reference: https://learn.microsoft.com/en-us/connectors/commondataserviceforapps/
17. Deep dive on specific Power Automate licenses: https://learn.microsoft.com/en-us/power-platform/admin/power-automate-licensing/deep-dive-on-specific-license
18. Pay-as-you-go meters: https://learn.microsoft.com/en-us/power-platform/admin/pay-as-you-go-meters
19. Power Automate pricing: https://www.microsoft.com/en-us/power-platform/products/power-automate/pricing
20. Types of Power Automate licenses: https://learn.microsoft.com/en-us/power-platform/admin/power-automate-licensing/types
21. Power Apps Developer Plan: https://learn.microsoft.com/en-us/power-platform/developer/plan
22. Important changes (deprecations) coming: https://learn.microsoft.com/en-us/power-platform/important-changes-coming
23. Microsoft 365 Business Basic product page (did not load; price taken from search snippet, unverified): https://www.microsoft.com/en-us/microsoft-365/business/microsoft-365-business-basic
24. Power Platform Licensing Guide, November 2026 (PDF): https://go.microsoft.com/fwlink/?linkid=2085130
25. Logic Apps usage metering, billing, and pricing: https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-pricing
26. Site designs and Power Automate tutorial (Request trigger "now PREMIUM"): https://learn.microsoft.com/en-us/sharepoint/dev/declarative-customization/site-design-trigger-flow-tutorial
27. Logic Apps pricing page: https://azure.microsoft.com/en-us/pricing/details/logic-apps/
28. Azure Retail Prices API, Logic Apps East US: https://prices.azure.com/api/retail/prices?$filter=serviceName eq 'Logic Apps' and armRegionName eq 'eastus'
29. Microsoft 365 Developer Program FAQ: https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program-faq
30. Microsoft 365 developer subscription in Visual Studio subscriptions: https://learn.microsoft.com/en-us/visualstudio/subscriptions/vs-m365
31. Email one-time passcode authentication: https://learn.microsoft.com/en-us/entra/external-id/one-time-passcode
32. Self-service sign-up overview: https://learn.microsoft.com/en-us/entra/external-id/self-service-sign-up-overview
33. Create an external tenant quickstart: https://learn.microsoft.com/en-us/entra/external-id/customers/quickstart-tenant-setup
34. External ID overview (feature comparison): https://learn.microsoft.com/en-us/entra/external-id/external-identities-overview
35. External ID FAQ: https://learn.microsoft.com/en-us/entra/external-id/customers/faq-customers
36. Approvals connector reference: https://learn.microsoft.com/en-us/connectors/approvals/
37. Office 365 Outlook connector reference: https://learn.microsoft.com/en-us/connectors/office365/
38. Microsoft Teams connector reference: https://learn.microsoft.com/en-us/connectors/teams/
39. SharePoint connector reference: https://learn.microsoft.com/en-us/connectors/sharepointonline/
40. Get started with Power Automate approvals: https://learn.microsoft.com/en-us/power-automate/get-started-approvals
41. Support for guest users in Power Automate: https://learn.microsoft.com/en-us/power-automate/share-guest-users
42. Avoid charges with your Azure free account: https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/avoid-charges-free-account
