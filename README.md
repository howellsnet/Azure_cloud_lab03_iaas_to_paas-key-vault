# Lab 03: Modernizing to PaaS and Securing Secrets

**👩🏾‍💻 Author:** Howells Ekwueme · <img width="50" height="30" alt="image" src="https://github.com/user-attachments/assets/6f6af6e0-7625-480e-abbc-81282da212e3" />
LinkedIn:https://www.linkedin.com/in/howells-e-ba338352/

🎥 Watch me build this lab!
👉 [![Watch the video](link_to_your_thumbnail_image)](link_to_your_loom_video)

## Overview

This lab replaces the self-managed database VM from Lab 02 with Azure SQL Database, stores the SQL password in Azure Key Vault, and lets the web server read it using a managed identity.

**Skills demonstrated:** PaaS migration, secrets management, managed identities, role-based access control (RBAC), least privilege and monitoring.

## Business Problem and Solution

**Problem:** Running your own database server takes patching and backup effort, and passwords kept in code or config files are easily leaked.

| Business need | How this solution helps |
|---|---|
| Less maintenance | Azure manages the database operating system, patching and backups. |
| Protect credentials | The password is stored in Key Vault instead of code. |
| Limit access | The VM can read secrets but cannot change them. |
| Visibility | Azure Monitor shows database usage. |

**Limitations:** No application is deployed, no data is migrated, and both services use public endpoints.

## Architecture

![Architecture diagram: vm-web-01 uses its managed identity to read the SQL password from Key Vault; an application would then connect to Azure SQL Database](<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 660" font-family="Arial, sans-serif" xmlns:c2pa="http://c2pa.org/manifest">
<defs><marker id="a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#1b1b1b"/></marker><marker id="g" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#8a9099"/></marker></defs>
<rect x="1" y="1" width="958" height="658" rx="18" fill="#fff" stroke="#d8dce1" stroke-width="2" />
<text x="40" y="48" font-size="20" fill="#1b1b1b" text-anchor="start" font-weight="bold">Modernizing to PaaS and Securing Secrets</text>
<text x="40" y="72" font-size="13" fill="#555" text-anchor="start">Lab 03: managed database, Key Vault and managed identity on Azure</text>
<rect x="40" y="96" width="880" height="500" rx="14" fill="#f3f9fd" stroke="#0078d4" stroke-width="2" />
<text x="62" y="125" font-size="14" fill="#0078d4" text-anchor="start" font-weight="bold">Microsoft Azure</text>
<rect x="345" y="146" width="270" height="80" rx="10" fill="#fff" stroke="#2e9e44" stroke-width="2" /><rect x="363" y="170" width="32" height="32" rx="6" fill="#2e9e44" stroke="#2e9e44" stroke-width="2" /><text x="379" y="191" font-size="11" fill="#fff" text-anchor="middle" font-weight="bold">VM</text><text x="407" y="175" font-size="14" fill="#1b1b1b" text-anchor="start" font-weight="bold">Web Server: vm-web-01</text><text x="407" y="194" font-size="12" fill="#555" text-anchor="start">rg-lab02-howells</text><text x="407" y="211" font-size="12" fill="#555" text-anchor="start">vnet-lab02 / snet-web</text>
<rect x="150" y="171" width="170" height="30" rx="15" fill="#fff" stroke="#2e9e44" stroke-width="2" />
<text x="235" y="191" font-size="12" fill="#1b1b1b" text-anchor="middle" font-weight="bold">Managed Identity</text>
<path d="M320 186H345" stroke="#2e9e44" stroke-width="2"/>
<rect x="650" y="146" width="240" height="80" rx="10" fill="#fff" stroke="#8a9099" stroke-width="2" stroke-dasharray="7 5"/><rect x="668" y="170" width="32" height="32" rx="6" fill="#8a9099" stroke="#8a9099" stroke-width="2" /><text x="684" y="191" font-size="11" fill="#fff" text-anchor="middle" font-weight="bold">VM</text><text x="712" y="175" font-size="14" fill="#1b1b1b" text-anchor="start" font-weight="bold">Database VM</text><text x="712" y="194" font-size="12" fill="#555" text-anchor="start">vm-db-01</text><text x="712" y="211" font-size="12" fill="#555" text-anchor="start">decommissioned</text>
<rect x="100" y="350" width="300" height="80" rx="10" fill="#fff" stroke="#8250df" stroke-width="2" /><rect x="118" y="374" width="32" height="32" rx="6" fill="#8250df" stroke="#8250df" stroke-width="2" /><text x="134" y="395" font-size="11" fill="#fff" text-anchor="middle" font-weight="bold">KEY</text><text x="162" y="379" font-size="14" fill="#1b1b1b" text-anchor="start" font-weight="bold">Azure Key Vault</text><text x="162" y="398" font-size="12" fill="#555" text-anchor="start">kv-lab03-howells (rg-lab03-howells)</text><text x="162" y="415" font-size="12" fill="#555" text-anchor="start">secret: SqlAdminPassword</text>
<rect x="560" y="350" width="300" height="80" rx="10" fill="#fff" stroke="#0078d4" stroke-width="2" /><rect x="578" y="374" width="32" height="32" rx="6" fill="#0078d4" stroke="#0078d4" stroke-width="2" /><text x="594" y="395" font-size="11" fill="#fff" text-anchor="middle" font-weight="bold">SQL</text><text x="622" y="379" font-size="14" fill="#1b1b1b" text-anchor="start" font-weight="bold">Azure SQL Database</text><text x="622" y="398" font-size="12" fill="#555" text-anchor="start">sql-server-howells / sqldb-app</text><text x="622" y="415" font-size="12" fill="#555" text-anchor="start">Basic tier, managed PaaS</text>
<rect x="605" y="490" width="240" height="80" rx="10" fill="#fff" stroke="#0f766e" stroke-width="2" /><rect x="623" y="514" width="32" height="32" rx="6" fill="#0f766e" stroke="#0f766e" stroke-width="2" /><text x="639" y="535" font-size="11" fill="#fff" text-anchor="middle" font-weight="bold">MON</text><text x="667" y="519" font-size="14" fill="#1b1b1b" text-anchor="start" font-weight="bold">Azure Monitor</text><text x="667" y="538" font-size="12" fill="#555" text-anchor="start">DTU percentage</text><text x="667" y="555" font-size="12" fill="#555" text-anchor="start">database metrics</text>
<rect x="100" y="490" width="300" height="80" rx="10" fill="#fff" stroke="#57606a" stroke-width="2" /><rect x="118" y="514" width="32" height="32" rx="6" fill="#57606a" stroke="#57606a" stroke-width="2" /><text x="134" y="535" font-size="11" fill="#fff" text-anchor="middle" font-weight="bold">ADM</text><text x="162" y="519" font-size="14" fill="#1b1b1b" text-anchor="start" font-weight="bold">Administrator</text><text x="162" y="538" font-size="12" fill="#555" text-anchor="start">Azure portal: stores the secret</text><text x="162" y="555" font-size="12" fill="#555" text-anchor="start">and assigns roles</text>
<path d="M420 226V290H250V347" fill="none" stroke="#1b1b1b" stroke-width="2" marker-end="url(#a)"/>
<path d="M540 226V290H690V347" fill="none" stroke="#1b1b1b" stroke-width="2" marker-end="url(#a)"/>
<path d="M710 430V487" fill="none" stroke="#1b1b1b" stroke-width="2" marker-end="url(#a)"/>
<path d="M250 490V433" fill="none" stroke="#1b1b1b" stroke-width="2" marker-end="url(#a)"/>
<path d="M770 226V347" fill="none" stroke="#8a9099" stroke-width="2" marker-end="url(#g)" stroke-dasharray="7 5"/>
<circle cx="335" cy="290" r="11" fill="#0078d4"/><text x="335" y="294" font-size="12" fill="#fff" text-anchor="middle" font-weight="bold">1</text>
<circle cx="615" cy="290" r="11" fill="#0078d4"/><text x="615" y="294" font-size="12" fill="#fff" text-anchor="middle" font-weight="bold">2</text>
<circle cx="710" cy="460" r="11" fill="#0078d4"/><text x="710" y="464" font-size="12" fill="#fff" text-anchor="middle" font-weight="bold">3</text>
<text x="335" y="271" font-size="12" fill="#1b1b1b" text-anchor="middle" font-weight="bold">Get the password</text>
<text x="335" y="316" font-size="11" fill="#555" text-anchor="middle">Key Vault Secrets User role</text>
<text x="615" y="271" font-size="12" fill="#1b1b1b" text-anchor="middle" font-weight="bold">Connect with the password</text>
<text x="615" y="316" font-size="11" fill="#555" text-anchor="middle">needs an app (not built here)</text>
<text x="728" y="464" font-size="11" fill="#555" text-anchor="start">Health metrics</text>
<text x="780" y="290" font-size="11" fill="#8a9099" text-anchor="start">replaced by</text>
<path d="M40 628H76" fill="none" stroke="#1b1b1b" stroke-width="2" marker-end="url(#a)"/>
<text x="86" y="632" font-size="12" fill="#555" text-anchor="start">Request flow</text>
<path d="M200 628H236" fill="none" stroke="#8a9099" stroke-width="2" marker-end="url(#g)" stroke-dasharray="7 5"/>
<text x="246" y="632" font-size="12" fill="#555" text-anchor="start">Replaced by a managed service</text>
<rect x="460" y="621" width="22" height="14" rx="3" fill="#2e9e44" stroke="#2e9e44" stroke-width="2" />
<text x="490" y="632" font-size="12" fill="#555" text-anchor="start">Identity with no stored password</text>
<metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTo4YmU5M2Y3ZS1mNzk2LTQ4M2QtOTFkMC00NjI1NTQ5N2UwZjMAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaFNwcZWhrR5rqx9l/Z2xWnAAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDpkNTgzNjZkNi0xZmVlLTQ1YmUtYmY0MC1kMWEyZjQ3Yzg1MzVscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNoR8X+bhHLtMWdHY6BXcg4ygAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggRu3GgreIj8K3UWGje1diziDmfzFMVz4WYEhIAfmi4nGkZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaEUNtJGrOVh3nXKEpnENTiIAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIC1yOOgCVd9v+iLnYyaIHEreuFJk0+049BJoc+QGzik5ZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GRw5Zmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjhiZTkzZjdlLWY3OTYtNDgzZC05MWQwLTQ2MjU1NDk3ZTBmMy9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjU3MmRhNDg0LWJmNWEtNDM2Mi1hYTEzLTU5NDRkMzc5M2YxMnJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCBG7caCt4iPwrdRYaN7V2LOIOZ/MUxXPhZgSEgB+aLicaJjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggvqjKDI6axUnXv+G8rgmR5SltGx9SewOcoqGVLU5j+f6iY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggs2XzC35klPKPm35gj8C4lNdyIr1xhHBDobh38ILi7Kh0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQCBH6Z4aIpUNTwEU8na1G9fVsSsCTQeD3HL3TjtCMjVxVzQf39l3JHYIXHHYFcRRx8qll41Q7A98m4SWiyQhTk8=</c2pa:manifest></metadata></svg><img width="218" height="150" alt="architecture" src="https://github.com/user-attachments/assets/58e24f29-8a5d-4ac4-a90f-2132cdfffb50" />
)

## Prerequisites

- An active Azure subscription
- Lab 02 completed, with `vm-web-01` running in `rg-lab02-howells`

## Resource Names

| Resource | Name |
|---|---|
| Resource group | `rg-lab03-howells` |
| SQL server | `sql-server-howells` |
| SQL database | `sqldb-app` |
| Key Vault | `kv-lab03-howells` |
| Region | East US (preferred) |

SQL server and Key Vault names must be globally unique. If one is taken, add numbers and update the commands below.

##🚀 Implementation

### 1. Remove the database VM

In `rg-lab02-howells`, delete `vm-db-01`, its OS disk, its network interface and `vm-db-01-nsg`. Keep the resource group and `vm-web-01`.

### 2. Create Azure SQL Database

1. Search **SQL databases** > **Create** > **SQL database**. Remove the free offer if it is applied.
2. Create resource group `rg-lab03-howells` and database `sqldb-app`.
3. Create server `sql-server-howells` with **SQL authentication**, admin `sqladmin` and a strong, unique password.
4. Set elastic pool **No**, environment **Development**, compute **DTU-based, Basic** (about $4.99/month) and backup redundancy **LRS**.
5. Under **Networking**, choose **Public endpoint**, allow Azure services and add your client IP. Keep TLS 1.2.
6. Skip Defender for SQL for this lab, then **Review + create**.

### 3. Create the Key Vault

1. Create `kv-lab03-howells` in `rg-lab03-howells`: **Standard** tier, **Azure RBAC** permission model, public access from all networks, purge protection disabled.
2. Under **Access control (IAM)**, assign yourself **Key Vault Administrator**. Wait 1–2 minutes.
3. Under **Objects > Secrets**, create `SqlAdminPassword` containing the SQL admin password.

### 4. Enable the managed identity and grant access

1. Open `vm-web-01` > **Identity** > **System assigned**, set **On** and save.
2. In `kv-lab03-howells` > **Access control (IAM)**, assign **Key Vault Secrets User** to the managed identity of `vm-web-01`.

## Validation

**Database metrics:** open `sqldb-app` > **Monitoring > Metrics** and select **DTU percentage** (Max). On a serverless tier, use **CPU percentage**.

**Secret access:** SSH to `vm-web-01` and run:

```bash
TOKEN=$(curl -s -H Metadata:true "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.net" | python3 -c 'import sys,json; print(json.load(sys.stdin)["access_token"])')

curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $TOKEN" "https://kv-lab03-howells.vault.azure.net/secrets/SqlAdminPassword?api-version=7.4"
```

**Expected result:** `200`. This confirms access without printing the password.

##🛡️ Security Considerations

- **Allow Azure services** admits connections from any Azure resource, including other customers'. For tighter control, turn it off and allow only the VM's public IP, or use a private endpoint.
- Anyone who can run commands on `vm-web-01` can use its identity to read the secret.
- In production, prefer Microsoft Entra authentication with the managed identity, so no SQL password is needed.
- Never commit passwords or tokens to GitHub.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Unauthorized to view secrets | Assign yourself Key Vault Administrator and wait a few minutes. |
| Validation returns `403` | Check the VM's role assignment and wait for it to take effect. |
| No metrics | Wait 5 minutes and refresh. |
| Wrong database name | Delete the database and create `sqldb-app` on the existing server. |

## Cleanup

Delete `rg-lab03-howells`. The deleted vault stays recoverable, and its name reserved, for 90 days unless you purge it under **Key vaults > Manage deleted vaults**. Delete `rg-lab02-howells` only if no later lab needs it.
