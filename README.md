I started in Performance Marketing and kept pulling the thread: from the ad to the data, from the data to the funnel, from the funnel to the systems behind it. Experimentation left me with one question I take everywhere: "Compared with what?"

Here I build tools with AI coding agents, following spec-driven development: the plan, the tests and the baseline a tool is compared with come before the code.

**Shipped**

- [privacy-kit](https://github.com/t-ff-tt/privacy-kit), v1.1 (December 2026): a gate that stops a commit or a push with a secret, or with someone's personal data, before it leaves your machine. Brazil's CPF, CNPJ and phone numbers are in.
  - **Tested:** an AI agent that never saw the code wrote 372 cases. Version 1.0 got all of them right, blind, and 1.1 still does.
  - **Compared with what?** Of the 44 secrets that both could read, the kit stopped 44, and gitleaks, a general scanner, 20. The cases follow the kit's own promise, which favors it.
  - **What it lets through** is listed in the open, in English and [in Portuguese](https://github.com/t-ff-tt/privacy-kit/blob/main/README.pt-BR.md).

**In progress**

- inbound-lead-desk (private until its release): someone fills in the form on a company's site, and then waits. This is the desk behind that form, so that every lead gets a first answer in time and none is forgotten. The AI reads each message and drafts the first e-mail; code scores the account, picks the salesperson and the deadline, and checks every rule; and nothing is sent, or written to the CRM, without a person's approval. The company is a fictitious Brazilian B2B fintech, and every lead is invented.
  - **Runs today:** a demo in one command, where 13 leads go from the form to the next step, the salesperson and the deadline, by the AI's recorded answers and by a keyword rule, each decision with its source.
  - **Ready for the evaluation:** 110 leads that I labeled before seeing any output, 30 of them kept blind. No results published until it runs.
  - **Now:** the rules that stop a bad draft before it can reach a lead.
