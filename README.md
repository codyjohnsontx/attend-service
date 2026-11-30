# attend-service

The service-department backend that [Attend](https://github.com/codyjohnsontx/ctxconnect), an AI-ranked shared SMS inbox for dealership service teams, connects to. It is planned as a C#/.NET API with a React front end that manages work orders, parts and customers in SQL Server, signs staff in with Entra ID, sends SMS through Twilio, imports a nightly parts-vendor file and routes warranty approvals through Power Automate. It will be deployed to Azure on free tiers.

The service-department vocabulary lives in [GLOSSARY.md](./GLOSSARY.md) and decisions in [docs/adr](./docs/adr).
