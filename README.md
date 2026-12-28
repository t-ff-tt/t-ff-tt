I started in Performance Marketing and kept pulling the thread: from the ad to the data, from the data to the funnel, from the funnel to the systems behind it. Experimentation left me with one question I take everywhere: "Compared with what?"

Here I build tools with AI coding agents, following spec-driven development: the plan, the tests and the baseline a tool is compared with come before the code.

**Shipped**

- [privacy-kit](https://github.com/t-ff-tt/privacy-kit), v1.1 (December 2026): a gate that stops a commit or a push with a secret, or with someone's personal data, before it leaves your machine. Brazil's CPF, CNPJ and phone numbers are in. An AI agent that never saw the code wrote 372 test cases, and the kit got all of them right: blind on v1.0, and again on this version. Compared with what? Of the 44 secrets that both could read, gitleaks, a general scanner, stopped 20, and the kit 44; the cases follow the kit's own promise, which favors it. What it lets through is listed in the open, and its README is in English and [in Portuguese](https://github.com/t-ff-tt/privacy-kit/blob/main/README.pt-BR.md).

**In progress**

- inbound-lead-desk (private until its release): someone fills in the form on a company's site, and then waits. This is the desk behind that form. The AI reads each message and drafts the first e-mail; code scores the account, picks the salesperson and the deadline, and checks every rule; and nothing is sent, or written to the CRM, without a person's approval. The aim: every lead gets a first answer in time, and none is forgotten. Version 2, an agent with limits, goes after the leads that stalled. The company is a fictitious Brazilian B2B fintech, and every lead is invented. Done so far: the plan, a first prototype compared with a keyword rule, and an evaluation set of 110 leads that I labeled before seeing any output, 30 of them kept blind. Now: the decision core. No numbers published until the evaluation measures them.
