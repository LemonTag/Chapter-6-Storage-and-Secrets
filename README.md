# Chapter-6-Storage-and-Secrets

## Scenario
2 to 3 sentences. What was the situation and what question did the investigation answer? Frame it like a work ticket, not homework.
My job is to trace the full flow from the storage account that holds the data to how its exposed on the network back to the vault the secret lives in.


## Environment
One list: platform, services, tools, access level. Honest framing: "live multi-user Azure training tenant, Reader access."
Platform: Microsoft Azure Environment: Live multi-user Azure training tenant Services: Azure Function App, Azure Storage Account, Microsoft Entra ID Tools: Azure Portal Access Level: Reader access

## Investigation
The core. Numbered steps IN YOUR OWN WORDS: what you looked at, what you found, what you concluded at each step. 6 to 12 screenshots of meaningful moments (portal views, query results, before/after).


## What broke / what surprised me
The most credible section in the document. Dead ends, wrong guesses, the thing that took an hour. Employers know real work is messy. This section separates you from certificate collectors.

## Findings and recommendations
What you determined, plus 2 or 3 recommendations as if you were reporting to the resource owner.

## What I learned
3 to 5 bullets. At least one technical, one "what I'd do differently."
1. Stop 1: The Data
   Went into the storage account cause that's where the data storage lives. Looked into the stmadhatlabchap6 I looked for the address and I looked at the blob to see the account for the hostname. 
<img width="632" height="460" alt="Screenshot 2026-12-16 164818" src="https://github.com/user-attachments/assets/04a14394-6e54-4d30-8942-cb9524ca01fe" />


2. Stop 2: The Key Posture
   The next one I'm looking at the allow storage account key access toggle is set to. This is where I go in the
<img width="941" height="512" alt="Screenshot 2026-12-16 165343" src="https://github.com/user-attachments/assets/b00cc878-a0ec-49c3-8d53-9c986f70f444" />

I then open the access control check ascess to teh iser assigned maged identity with read/write permission

<img width="632" height="460" alt="Screenshot 2026-12-16 164818" src="https://github.com/user-attachments/assets/2f1d912d-0137-4370-9402-7286da94f7ce" />

That's where I found the one that holds it.

3. Stop 3: The Network
   I open the account storage networrk. The public network is disabled. Endpoints tab, there is an approved Private Endpoint that's sitting in the same resource group
<img width="1106" height="456" alt="Screenshot 2026-12-16 165759" src="https://github.com/user-attachments/assets/0b12e843-a99f-45df-822c-11eb243baf24" />

4. Stop 4: The Secret
   I'm am digging into the kv-madhat-lab-chap6 where I have the key vault secrets user assigned on the vault. 
<img width="1700" height="672" alt="Screenshot 2026-12-16 175209" src="https://github.com/user-attachments/assets/421ea93b-0139-4d53-9148-b191cce3446c" />

I then I went to app-db-connection to see what the current version is 
<img width="1067" height="518" alt="image" src="https://github.com/user-attachments/assets/d3298e7e-db32-4845-8171-fbda195fd10e" />

5. Stop 5: The loot
So what happen a developer needed a copy of the customer database for a quick migration test. they spun up a throwaway account droppd an export in a container, and flipped the container to public so their script could grab it without dealing with authentication. 
I sign out Azure and look into the url https://stmadhatlabbackup.blob.core.windows.net/db-backups?restype=container&comp=list 

<img width="451" height="215" alt="Screenshot 2026-12-16 180325" src="https://github.com/user-attachments/assets/ed16f99e-e814-4fee-864e-59c8c5179d68" />

I then open the url from the XML and found the flag from it.
<img width="664" height="143" alt="Screenshot 2026-12-16 180533" src="https://github.com/user-attachments/assets/95f08926-feff-4949-b3da-4a147c091e15" />

THE FIVE STOPS ARE YOUR STRUCTURE

The lab hands you the outline. Use it, because it's the order a real data-trace runs in.





THE DATA: Which storage account, what type, what redundancy. Where does the data actually live?



THE KEY POSTURE: Is shared-key access even on the table or is identity the only way in? What can the app's identity actually do?



THE NETWORK: How does traffic reach the data without crossing the public internet?



THE SECRET: How does the app get its connection string at runtime without hardcoding it anywhere?



THE SECOND COPY: The ticket didn't mention that...



hat are the implications of not having PIM. Or what if interns or even seniors deploy resources carelessly without reviewing anything?
