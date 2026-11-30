# Build a fictional customer onboarding page

[Customer onboarding automation](https://noca.ai/solutions/customer-onboarding/) is the Noca solution this demo belongs to. This repository holds a short prompt for a public page with fictional data. It does not connect to a live system.

## What the demo does

The page shows customer Harbor Analytics GmbH, contact Maya Cohen, and three welcome tasks. Changing a task status downloads the record. It does not sign in to a CRM.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  page[Public page] --> change[Change the task status]
  change --> file[Download onboarding record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change the task status and download the onboarding record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=customer-onboarding-demo).

## The exact prompt

```text
Create a public customer onboarding page. Prefill customer Harbor Analytics GmbH, contact Maya Cohen, and a welcome task list of three items. Changing a task status downloads the record. No login and no CRM.
```

## How it works

The prompt asks for the page and the fictional records. Noca builds the page. This repository stores the prompt and the product links. It does not call an outside API. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live CRM?

No. Harbor Analytics GmbH, Northwind Labs, and Maya Cohen are fictional. Do not add a live CRM connection to this sample.

### What should happen when the task status changes?

The page should download an updated onboarding record. A dialog with only Done is not enough for this demo.

### Can I run this from Claude or ChatGPT?

Yes, through the Noca MCP Server, once a real connection exists. Do not paste a workspace URL into this repo.

### Why is there no local script?

A local script would not show the Noca solution. The published page is the demo.

### How is this different from the vendor onboarding demo?

The vendor demo is a supplier approval record. This demo is a customer welcome task list.

## Related Noca products

- [Customer onboarding automation](https://noca.ai/solutions/customer-onboarding/)
- [AI Form Builder](https://noca.ai/ai-form-builder/)
- [E-Signature](https://noca.ai/e-signature/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- Solution: [Customer onboarding automation](https://noca.ai/solutions/customer-onboarding/)
- Customer story: [Pioneer Wealth Management](https://noca.ai/customers/pioneer-wealth-management/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
