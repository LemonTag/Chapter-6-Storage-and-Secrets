# Chapter 6 – Storage and Secrets Investigation

## Scenario

The task was to investigate how customer data moves through the Azure environment, from the storage account holding the data to its network exposure and the Key Vault holding the application's connection secret.

The investigation also aimed to determine whether the primary storage account was properly protected and whether additional storage resources introduced unintended public exposure.

---

## Environment

| Component | Details |
|---|---|
| Platform | Microsoft Azure |
| Environment | Live multi-user training tenant |
| Compute | Azure Function App |
| Storage | Azure Storage Account |
| Identity | Microsoft Entra ID |
| Secrets | Azure Key Vault |
| Networking | Private Endpoint |
| Tools | Azure Portal, Web Browser |
| Access Level | Reader |

---

## Investigation

The investigation followed five stops to trace the application's data, access permissions, network connectivity, secrets, and potential secondary data exposure.

### Stop 1 – THE DATA: Storage Account

**Objective:** Identify where application data is stored and determine its storage endpoint.

**Investigation:**

- Opened the storage account `stmadhatlabchap6`.
- Examined the Blob service.
- Located the storage account hostname and Blob endpoint.
- Identified where the application's stored data resides.

**Finding:**

The primary customer data is stored in the Azure Blob Storage account `stmadhatlabchap6`.

The Blob endpoint is the address applications use to communicate with the storage service.

**Storage Endpoint:**
```text
https://stmadhatlabchap6.blob.core.windows.net/
```

**Screenshot – Storage Account Overview**

![Storage Account Overview](https://github.com/user-attachments/assets/04a14394-6e54-4d30-8942-cb9524ca01fe)

**Additional information to verify:** Account kind and redundancy configuration.

---

### Stop 2 – THE KEY POSTURE: Identity & Access

**Objective:** Examine how the application authenticates to the storage account and what permissions its identity has.

**Investigation:**

- Checked the `Allow storage account key access` setting.
- Opened Access Control (IAM).
- Reviewed the assigned managed identity.
- Identified an identity with read/write permissions.

**Finding:**

The storage account uses identity-based access rather than shared-key authentication.

The application uses a managed identity with permissions to access the storage account.

Managed identities reduce the need to store credentials directly in application configuration.

**Security Consideration:**

The application's identity should only have the permissions necessary to perform its assigned tasks. Excessive permissions could increase the impact of a compromised application.

**Screenshot – Managed Identity Permissions**

![Managed Identity Permissions](https://github.com/user-attachments/assets/b00cc878-a0ec-49c3-8d53-9c986f70f444)

**Screenshot – Storage Key Access**

![Storage Key Access](https://github.com/user-attachments/assets/2f1d912d-0137-4370-9402-7286da94f7ce)

---

### Stop 3 – THE NETWORK: Private Connectivity

**Objective:** Determine whether the storage account is accessible through the public internet or restricted to private connectivity.

**Investigation:**

- Opened the storage account's Networking blade.
- Checked Public Network Access.
- Confirmed that public network access was disabled.
- Examined the Private Endpoints tab.
- Identified an approved Private Endpoint in the same resource group.

**Finding:**

The primary storage account is configured for private network connectivity through an approved Private Endpoint.

The Private Endpoint provides a private IP address that allows resources within the connected network to communicate with Blob Storage.

With public network access disabled, the storage account cannot be accessed through its public network endpoint.

**Security Consideration:**

Private connectivity reduces exposure to unauthorized connections originating outside the approved network path.

Private DNS resolution must also direct the Blob hostname to the appropriate private IP address.

**Screenshot – Storage Network Configuration**

![Storage Network Configuration](https://github.com/user-attachments/assets/0b12e843-a99f-45df-822c-11eb243baf24)

---

### Stop 4 – THE SECRET: Azure Key Vault

**Objective:** Trace where the application's database connection secret is stored and how the application retrieves it.

**Investigation:**

- Opened Key Vault `kv-madhat-lab-chap6`.
- Reviewed the Key Vault access permissions.
- Identified the Key Vault Secrets User role assignment.
- Opened the `app-db-connection` secret.
- Examined its current version.

**Finding:**

The application uses Azure Key Vault to store its database connection secret separately from the application itself.

The application's managed identity uses the Key Vault Secrets User role to retrieve secrets.

This allows the application to retrieve sensitive information at runtime instead of hardcoding credentials into its source code.

**Security Consideration:**

Access to Key Vault should be restricted to authorized identities. Secrets should also have appropriate expiration, rotation, and monitoring policies.

**Screenshot – Key Vault Permissions**

![Key Vault Permissions](https://github.com/user-attachments/assets/421ea93b-0139-4d53-9148-b191cce3446c)

**Screenshot – Database Connection Secret**

![Database Connection Secret](https://github.com/user-attachments/assets/d3298e7e-db32-4845-8171-fbda195fd10e)

---

### Stop 5 – THE LOOT: Publicly Exposed Backup

**Objective:** Determine whether other storage resources introduce an unintended public data exposure path.

**Scenario:**

A developer needed a copy of the customer database for a quick migration test.

They created a temporary storage account, uploaded a database export into a container, and enabled public access so their script could retrieve the files without authentication.

**Investigation:**

- Signed out of the Azure Portal.
- Opened the backup storage container directly through its URL.
- Confirmed that the container listing was accessible without Azure authentication.
- Examined the XML response.
- Followed the Blob URL provided in the response.
- Retrieved the file containing the lab flag.

**Test URL:**

```text
https://stmadhatlabbackup.blob.core.windows.net/db-backups?restype=container&comp=list
```

**Finding:**

The backup storage account `stmadhatlabbackup` exposed its container contents publicly.

Unlike the primary storage account, which used identity-based access and private network connectivity, the secondary storage account allowed unauthenticated access to its container listing and the exposed lab file.

This created an additional path to potentially sensitive customer data outside the intended security controls.

**Screenshot – Public Container Listing**

![Public Container Listing](<img width="415" height="206" alt="Screenshot 2026-12-18 135402" src="https://github.com/user-attachments/assets/889144c0-1b9a-4603-9672-bd17844f1261" />
)

**Screenshot – Retrieved Blob and Lab Flag**

![Retrieved Blob and Flag](https://github.com/user-attachments/assets/95f08926-feff-4949-b3da-4a147c091e15)

---

## What Broke / What Surprised Me

During the investigation, I discovered an unexpected second copy of the data that was publicly accessible.

What surprised me most was that this secondary copy was not known to the people involved in the original investigation.

The primary storage account had security controls in place, including identity-based access and private network connectivity. However, the secondary storage account introduced a completely different exposure risk.

This showed me that securing the primary storage account does not guarantee that every copy of the data is protected.

The biggest lesson was that I needed to look beyond the original storage account and investigate where else the data might exist.

---

## Findings and Recommendations

### Findings

- The primary customer data is stored in Azure Blob Storage.
- The application uses identity-based access and managed identities to access Azure resources.
- The primary storage account has public network access disabled and uses an approved Private Endpoint.
- Azure Key Vault stores the application's database connection secret.
- An unexpected secondary storage account, `stmadhatlabbackup`, exposed its container contents publicly.
- The secondary storage account was not known to the people involved in the original investigation, creating a gap in data ownership and security oversight.
- The secondary storage account bypassed the intended security posture of the primary storage environment.

### Recommendations

**1. Remove unnecessary copies**

Once a secondary copy is no longer needed, securely delete it after confirming ownership, retention requirements, and backup policies.

**2. Review and restrict public access**

Investigate the secondary storage account's permissions and disable public access unless there is an explicitly approved business requirement.

Review access logs to determine whether unauthorized users accessed the exposed files.

**3. Improve communication and storage inventory**

Document all storage locations and secondary copies. Require developers to communicate when additional copies of customer data are created.

Storage resources should have an assigned owner, documented purpose, and appropriate security controls.

---

## What I Learned

- **Technical:** I learned how Azure Blob Storage, Private Endpoints, managed identities, and Key Vault work together to protect application data.
- **Data Exposure:** Securing the primary storage account does not automatically secure secondary copies. Every copy needs to be investigated.
- **Communication:** I learned the importance of communicating with resource owners and team members, especially when discovering storage locations that nobody knew existed.
- **Data Management:** Unnecessary copies should be securely deleted once they are no longer needed, following the organization's retention and backup policies.
- **What I Would Do Differently:** In future investigations, I would check for secondary storage locations earlier instead of focusing only on the primary storage account.

---

## Additional Security Question – What Are the Implications of Not Having PIM?

**Privileged Identity Management (PIM)** helps organizations manage privileged access by allowing users to activate elevated permissions only when needed.

Without PIM, organizations risk leaving users with permanent privileged permissions instead of granting elevated access temporarily.

For example, an intern or senior developer might receive Contributor permissions to deploy a temporary resource. If those permissions are never reviewed or removed, they could continue making changes to sensitive resources.

Careless deployments can introduce security weaknesses such as:

- Publicly exposed storage accounts.
- Incorrect network configurations.
- Excessive permissions.
- Misconfigured access controls.

Attackers could exploit these weaknesses to access sensitive customer information or disrupt business operations.

**My takeaway:** PIM helps reduce standing privileges, but organizations must also review role assignments, monitor changes, and ensure temporary permissions are removed when they are no longer required.
