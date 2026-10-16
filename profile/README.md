<div align="center">
  <h1>KartaFI</h1>
</div>

Microservices-based financial document platform automating secure generation and lifecycle management for resumes, invoices, and paystubs.

 Repository Name | Description | Visibility | Team Access | Tech |
| :--- | :--- | :--- | :--- | :--- |
| identity-service | Manages authentication, MFA, and Multi-Tenant Role-Based Access Control (RBAC). | `Private` | Platform Security | React, SpringBoot & Java |
| settings-service | Core application profiles, local tax bracket rules, and platform configuration metadata. | `Private` | Product Core | Ktor with kotlin |
| document-service | Shared utility engine for HTML-to-PDF rendering, crypto-signing, and AWS S3 syncing. | `Private` | Infrastructure | dotnet with c# |
| storage-service | AWS S3 Presigned URL Engine | `Private` | Stateless | Ktor (Kotlin) | 
| billing-service | Unified financial engine processing automated client invoicing and employee paystub payroll. | `Private` | FinTech Team | Angular, SpringBoot & Kotlin |
| resume-service | Human resources data management, resume parsing engines, and candidate portfolio logic. | `Private` | Product Core | React, dotnet & C# |
| notification-service | Asynchronous alert pipeline managing automated emails, SMS, and webhook dispatches. | `Private` | Infrastructure | dotnet & C# |
| audit-service | Immutable, tamper-proof security logging for regulatory compliance (SOC2/GDPR) across data touchpoints. | `Private` | Compliance | Ktor with kotlin | 
| tally-service | Core double-entry accounting engine and journal manager for the corporate chart of accounts. | `Private` | Product Core | dotnet with c# |
| vista-service | Financial intelligence engine and real-time visualization layer for tax-ready corporate statements. | `Private` | Compliance | SpringBoot and Java |
| intake-service | Parses your raw monthly bank CSV uploads. | `Private` | Product Core | dotnet with C# |

* compensation ( Houses employee profiles, direct deposit banking details, wage configurations, and historical payslip tracking. )
* remit ( Manages the high-stakes calculations for Canadian tax brackets, CPP/EI deductions, and packages your T4 summaries for secure electronic delivery to the CRA. )
