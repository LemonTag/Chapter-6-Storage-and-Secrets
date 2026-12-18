# Chapter-6-Storage-and-Secrets

## Scenario
1. Scenario
The task was to investigate how customer data moves through the Azure environment, from the storage account holding the data to its network exposure and the Key Vault holding the application's connection secret.

The investigation also aimed to identify whether the storage account was properly protected and whether any other storage resources exposed customer data to the public internet.


## Environment
Component

Details

Platform Microsoft Azure

Environment Live multi-user training tenant

Compute Azure Function App

Storage Azure Storage Account

Identity Microsoft Entra ID

Secrets Azure Key Vault

Networking Private Endpoint

Tools Azure Portal, Web Browser

Access Reader access

## Investigation
1. Stop 1 – The Data: Storage Account

Objective: Identify where application data is stored and determine its storage endpoint.

Opened the storage account stmadhatlabchap6.

Examined the Blob service.

Located the storage account hostname and blob endpoint.

Identified where the application's stored data resides.

Finding: The storage account provides the blob storage endpoint used to access application data.
<img width="632" height="460" alt="Screenshot 2026-12-16 164818" src="https://github.com/user-attachments/assets/04a14394-6e54-4d30-8942-cb9524ca01fe" />


2. Stop 2 – The Key Posture: Identity & Access

Objective: Examine how the application authenticates to the storage account.

Checked the Allow storage account key access setting.

Opened Access Control (IAM).

Reviewed the assigned user-managed identity.

Identified an identity with read/write permissions.

Finding: The application has a managed identity with permissions to access the storage account. Managed identities reduce the need to store credentials directly in application configuration.
<img width="941" height="512" alt="Screenshot 2026-12-16 165343" src="https://github.com/user-attachments/assets/b00cc878-a0ec-49c3-8d53-9c986f70f444" />

Storage Key Access:

<img width="632" height="460" alt="Screenshot 2026-12-16 164818" src="https://github.com/user-attachments/assets/2f1d912d-0137-4370-9402-7286da94f7ce" />

Managed Identity Permissions

3. Stop 3 – The Network: Private Connectivity

Objective: Determine whether the storage account is accessible through the public internet or restricted to private connectivity.

Opened the storage account's Networking blade.

Checked Public Network Access.

Confirmed that public network access was disabled.

Examined the Private Endpoints tab.

Identified an approved Private Endpoint in the same resource group.

Finding: The primary storage account is configured for private network connectivity through an approved Private Endpoint.

This reduces exposure to unauthorized connections originating outside the approved network path.
<img width="1106" height="456" alt="Screenshot 2026-12-16 165759" src="https://github.com/user-attachments/assets/0b12e843-a99f-45df-822c-11eb243baf24" />

4. Stop 4 – The Secret: Azure Key Vault

Objective: Trace where the application's database connection secret is stored.

Opened Key Vault kv-madhat-lab-chap6.

Reviewed the Key Vault access permissions.

Identified the Key Vault Secrets User role assignment.

Opened the app-db-connection secret.

Examined its current version.

Finding: The application uses Azure Key Vault to store its database connection secret separately from the application itself.

 Key Vault Permissions:

<img width="1700" height="672" alt="Screenshot 2026-12-16 175209" src="https://github.com/user-attachments/assets/421ea93b-0139-4d53-9148-b191cce3446c" />

Database Connection Secret:
<img width="1067" height="518" alt="image" src="https://github.com/user-attachments/assets/d3298e7e-db32-4845-8171-fbda195fd10e" />

5. Stop 5 – The Loot: Publicly Exposed Backup

Objective: Determine whether other storage resources introduce an unintended public data exposure path.

Scenario:

A developer needed a copy of the customer database for a quick migration test. They created a temporary storage account, uploaded a database export into a container, and enabled public access so their script could retrieve the files without authentication.

Investigation:

Signed out of the Azure Portal.

Opened the backup storage container directly through its URL.

Confirmed that the container listing was accessible without Azure authentication.

Examined the XML response.

Followed the blob URL provided in the response.

Retrieved the file containing the lab flag.

Test URL:

https://stmadhatlabbackup.blob.core.windows.net/db-backups?restype=container&comp=list

Finding: The backup storage account stmadhatlabbackup exposed its container contents publicly.

This bypassed the authentication protections used by the primary storage account and created an unintended path to potentially sensitive customer data.

<details>
<summary><b>Public Container Listing</b></summary>



</details>

<img width="451" height="215" alt="Screenshot 2026-12-16 180325" src="https://github.com/user-attachments/assets/ed16f99e-e814-4fee-864e-59c8c5179d68" />


<details>
<summary><b> Retrieved Blob and Flag</b></summary>



</details>
<img width="664" height="143" alt="Screenshot 2026-12-16 180533" src="https://github.com/user-attachments/assets/95f08926-feff-4949-b3da-4a147c091e15" />




## What broke / what surprised me
During the investigation, I discovered an unexpected second copy of the data that was publicly accessible. What surprised me most was that this secondary copy was not known to the people involved in the original investigation.

This showed me that securing the primary storage account does not guarantee that every copy of the data is protected. A secondary copy can introduce a separate security risk if it is overlooked or does not follow the same security controls.

The biggest lesson was that I needed to look beyond the original storage account and investigate where else the data might exist.




## Findings and recommendations
### Findings

- The primary customer data is stored in Azure Blob Storage.
- The application uses identity-based access and a managed identity to retrieve secrets from Key Vault.
- The storage network configuration uses a private connectivity approach.
- An unexpected second copy of the data was discovered with public accessibility.
- The secondary copy was not known to the people involved in the investigation, creating a potential gap in data ownership and security oversight.

### Recommendations

1. **Remove unnecessary copies:** Once a secondary copy is no longer needed, securely delete it after confirming ownership, retention requirements, and backup policies.
2. **Review public access:** Investigate the secondary copy's permissions and restrict public access immediately if it is not explicitly required.
3. **Improve communication and inventory:** Document all storage locations and secondary copies, and notify the responsible resource owners whenever additional copies are created.



## What I learned
- **Technical:** I learned how Azure Blob Storage, Private Endpoints, managed identities, and Key Vault work together to protect application data.
- **Data exposure:** Securing the primary storage account does not automatically secure secondary copies. Every copy needs to be investigated.
- **Communication:** I learned the importance of communicating with resource owners and team members, especially when discovering storage locations that nobody knew existed.
- **Data management:** Unnecessary copies should be securely deleted once they are no longer needed, following the organization's retention and backup policies.
- **What I would do differently:** In future investigations, I would check for secondary storage locations earlier instead of focusing only on the primary storage account.

Additional Security Question: What Are the Implications of Not Having PIM?

Without PIM, organizations risk leaving users with permanent privileged permissions instead of granting elevated access only when needed.

For example, an intern or senior developer might receive Contributor permissions to deploy a temporary resource. If those permissions are never reviewed or removed, they could continue making changes to sensitive resources.

Careless deployments can introduce vulnerabilities such as publicly exposed storage accounts, incorrect network configurations, and excessive permissions.

Attackers could exploit these weaknesses to access sensitive customer information or disrupt business operations.




THE FIVE STOPS ARE YOUR STRUCTURE

The lab hands you the outline. Use it, because it's the order a real data-trace runs in.



THE DATA: Which storage account, what type, what redundancy. Where does the data actually live?
The customer data is stored in the Azure Blob Storage account stmadhatlabchap6.
- Storage account: stmadhatlabchap6
- Service: Azure Blob Storage
- Blob endpoint: https://stmadhatlabchap6.blob.core.windows.net


THE KEY POSTURE: Is shared-key access even on the table or is identity the only way in? What can the app's identity actually do?
The storage account uses identity-based access rather than shared-key authentication.

The application must authenticate using an identity and receive the appropriate permissions to access the storage account.


THE NETWORK: How does traffic reach the data without crossing the public internet?

The application reaches Blob Storage through a private network connection using an IP address assigned to the Private Endpoint.

This allows the application to communicate with the storage account without requiring traffic to travel over the public internet.

THE SECRET: How does the app get its connection string at runtime without hardcoding it anywhere?
Azure Key Vault stores the application's secret information.

The application uses a managed identity to authenticate to Key Vault, with the Key Vault Secrets User role providing permission to read secrets.


THE SECOND COPY: The ticket didn't mention that...
During the storage investigation, I identified an unexpected secondary copy of the data that was not included in the original application architecture.

The secondary copy appears to be publicly accessible, creating a potential exposure of customer data outside the intended private storage environment.



