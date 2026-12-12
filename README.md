I started in Performance Marketing and kept pulling the thread: from the ad to the data, from the data to the funnel, from the funnel to the systems behind it. Experimentation left me with one question I take everywhere: "Compared with what?"

Here I build tools with AI coding agents, following spec-driven development: the plan, the tests and the baseline a tool is compared with come before the code.

**Shipped**

- [privacy-kit](https://github.com/t-ff-tt/privacy-kit), v1.0 (December 2026): a pre-commit gate that guards a code repository against careless leaks of secrets and of customers' personal data, the kind RevOps work handles. It stops a commit or a push holding a private key, a token with one of six vendors' prefixes, a password assignment, a URL with credentials, a .env file, a CPF, a CNPJ, a Brazilian phone number, an e-mail address, a home folder's path or a term of your private list. On a blind reserve of 372 cases, written before any code by an agent that never saw the code and run once after the code froze: 372 of 372 measured as expected (the reserve's cases alone); what it does not catch is in its README.

**In progress**

- inbound-lead-desk (private until its release): every inbound lead of a fictitious Brazilian B2B fintech gets a first answer within its deadline, and the leads that stall after it are not forgotten. Version 1 is a workflow with the AI at its edges, and nothing is sent without a person's approval; version 2 is an agent with limits. Done so far: the PRD and a ten-milestone roadmap, written before any product code, and a first prototype compared with a simple keyword baseline on a handful of cases I labeled blind. Next: the evaluation set. No numbers published until the evaluation measures them.
