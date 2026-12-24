# Speed-to-Lead (n8n demo)

When someone asks for a quote, this workflow saves them in HubSpot, tells the team to call, and sends the person a personal reply. In my latest two runs, the whole workflow finished in 3 to 5 seconds.

**[Watch the demo](https://www.loom.com/share/6ca7efb4d6c64cef99677093d6deac00)**

This is a demo, not a client project. Summit Roofing Co. is a made-up company, and I only tested it with my own email addresses.

## How it works

![The workflow in n8n after a successful run: Lead form, Clean lead, Save to HubSpot, Alert team, Reply to lead](workflow.png)

| Step | What it does |
|---|---|
| **Lead form** | An n8n form stands in for the ad form. In a real build, this would be Facebook Lead Ads or the company's website form. |
| **Clean lead** | Removes extra spaces, splits the name and puts the email in lowercase. |
| **Save to HubSpot** | Creates the contact, or updates it if the email is already there, so the same person doesn't appear twice. |
| **Alert team** | Emails the team the lead's details, with a note to call within 5 minutes. |
| **Reply to lead** | Sends the lead a short email with their name and the service they asked for. |

## Why it's built this way

- **The team is alerted before the lead gets a reply.** The phone call matters most, so if the reply fails, the team already knows about the lead.
- **A HubSpot problem doesn't lose the lead.** The workflow keeps going, and the alert says "NOT SAVED in HubSpot. Please add this lead by hand."
- **The emails read from Clean lead, not the step before them.** HubSpot and Gmail return their own data, so the lead's details would be missing otherwise.
- **The value boxes start right at `{{`.** While building this, I found a hidden tab in front of the email and phone values. `.trim()` didn't remove it, because anything outside the braces is kept as plain text.

## What was tested

**With real HubSpot and Gmail (Dec 24, 2026):** two runs on n8n 2.35.7. Both emails arrived, and the second run updated the same contact with a new phone number instead of adding a duplicate.

The first run also showed a mistake: the alert gave the time in New York time but labeled it Central. The time zone is now set inside the email, and the second run was correct.

**With stand-ins, so HubSpot and Gmail could fail on purpose:**

| Case | Result |
|---|---|
| Extra spaces and capital letters in the form | Cleaned before saving |
| One-word name and no ZIP code | Both emails still read normally |
| HubSpot is down | Both emails sent, and the alert says the lead wasn't saved |
| The team alert fails | The lead still gets a reply |

The video shows the first version, from early December. The HubSpot failure handling and the time zone fix came after it.

## Try it

1. In n8n, create a workflow and choose **Import from file**, then pick `speed-to-lead.json`.
2. In **Save to HubSpot**, add a HubSpot Service Key with permission to read and write contacts.
3. In **Alert team** and **Reply to lead**, choose your Gmail account.
4. In **Alert team**, change `team@example.com` to your own address.
5. Click **Execute workflow** and fill in the form with your own email. It sends real emails.

The file has no keys or account details in it.

## Limits

- It only runs while n8n is running. Mine is on my laptop.
- If the team alert fails, nobody is told. The lead is still in HubSpot, but n8n marks the run as successful, so the error only shows inside that step.
- If an existing contact fills in the form again, their HubSpot lead status goes back to New.
- The service they asked for goes in the emails, not in HubSpot.

## Next

- Run it on a server that stays on.
- Send failures to a separate alert.
- Save the requested service in HubSpot.

I built and tested the first version in n8n with AI guidance. AI tools also helped me prepare this file, add the failure handling and test it. More of my work: [vonmarie-dev.vercel.app](https://vonmarie-dev.vercel.app/)
