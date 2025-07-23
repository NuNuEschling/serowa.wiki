Welcome to the serowa wiki!

PnP PowerShell │
├── Platform
│   ├── Open Source (GitHub) [Banane](http://gogle.com)
│   ├── Developed in C# (.NET Standard)
│   ├── Runs on Windows, Linux, Mac (via PowerShell Core)
│   └── Installable via PowerShell Gallery:
│       └── Install-Module PnP.PowerShell
│
├── Connection / Authentication
│   ├── Connect-PnPOnline
│   │   ├── With Username/Password (not recommended)
│   │   ├── With App-Only Certificate
│   │   ├── With Device Login
│   │   └── With Managed Identity (e.g., in Azure Runbooks)
│   └── Multi-Tenant capable (with limitations)
│
├── Supported Services
│   ├── SharePoint Online
│   │   ├── Sites, Lists, Libraries
│   │   ├── Content Types, Columns, Views
│   │   └── Modern Pages, Web Parts
│   ├── Microsoft Teams
│   │   ├── Create Teams, Create Channels
│   │   └── Manage Members
│   ├── Microsoft 365 Groups
│   ├── OneDrive for Business
│   ├── Planner (limited)
│   └── Microsoft Graph (partially, via `-Graph` Cmdlets)
│
├── Core Functions
│   ├── Management & Automation
│   │   ├── Sites and Structure
│   │   ├── User Permissions
│   │   └── Branding & Theming
│   ├── Provisioning
│   │   ├── PnP Provisioning Templates (XML or JSON)
│   │   └── Get-/Apply-PnPProvisioningTemplate
│   ├── Migration & Data Access
│   │   ├── Export/Import List Content
│   │   └── Upload/Download Files
│   └── CI/CD & DevOps
│       └── Integrable with Azure DevOps, GitHub Actions, etc.
│
├── Extension & Custom Code
│   ├── Build Custom Scripts & Modules
│   ├── Cmdlets can be combined with Graph API
│   └── Can be extended with PowerShell Classes/Functions
│
└── Resources
    ├── GitHub: https://github.com/pnp/powershell
    ├── Docs: https://pnp.github.io/powershell
    ├── Community Calls (twice a month)
    └── Issues, Pull Requests & Roadmap publicly accessible
This st
