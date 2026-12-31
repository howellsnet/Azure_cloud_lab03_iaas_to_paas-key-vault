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

![Architecture diagram: vm-web-01 uses its managed identity to read the SQL password from Key Vault; an application would then connect to Azure SQL Database](<img width="218" height="150" alt="architecture" src="https://github.com/user-attachments/assets/47469523-3793-4d63-b51d-407950a43142" />)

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
