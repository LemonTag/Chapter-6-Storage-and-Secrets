# Chapter-6-Storage-and-Secrets

## Scenario
2 to 3 sentences. What was the situation and what question did the investigation answer? Frame it like a work ticket, not homework.

## Environment
One list: platform, services, tools, access level. Honest framing: "live multi-user Azure training tenant, Reader access."

## Investigation
The core. Numbered steps IN YOUR OWN WORDS: what you looked at, what you found, what you concluded at each step. 6 to 12 screenshots of meaningful moments (portal views, query results, before/after).

## What broke / what surprised me
The most credible section in the document. Dead ends, wrong guesses, the thing that took an hour. Employers know real work is messy. This section separates you from certificate collectors.

## Findings and recommendations
What you determined, plus 2 or 3 recommendations as if you were reporting to the resource owner.

## What I learned
3 to 5 bullets. At least one technical, one "what I'd do differently."

THE FIVE STOPS ARE YOUR STRUCTURE

The lab hands you the outline. Use it, because it's the order a real data-trace runs in.





THE DATA: Which storage account, what type, what redundancy. Where does the data actually live?



THE KEY POSTURE: Is shared-key access even on the table or is identity the only way in? What can the app's identity actually do?



THE NETWORK: How does traffic reach the data without crossing the public internet?



THE SECRET: How does the app get its connection string at runtime without hardcoding it anywhere?



THE SECOND COPY: The ticket didn't mention that...



hat are the implications of not having PIM. Or what if interns or even seniors deploy resources carelessly without reviewing anything?
