I build tools with AI agents for RevOps and GTM operations, following spec-driven development: the plan and the tests come before the code, and I measure what the tools do before I claim it.

**Shipped**

- **[privacy-kit](https://github.com/t-ff-tt/privacy-kit)**, v1.0 (December 2026): a pre-commit gate that guards a code repository against careless leaks of secrets and of customers' personal data, the kind RevOps work handles. It stops a commit or a push holding a private key, a token with one of six vendors' prefixes, a password assignment, a URL with credentials, a .env file, a CPF, a CNPJ, a Brazilian phone number, an e-mail address, a home folder's path or a term of your private list. On a blind reserve of 372 cases, written before any code by an agent that never saw the code and run once after the code froze: 372 of 372 measured as expected (the reserve's cases alone; what it does not catch is in its README).

**In planning**

- **inbound-lead-desk**: every inbound lead of a fictitious Brazilian B2B fintech gets a first answer within its deadline, and the leads that stall after it are not forgotten. Version 1 is a workflow with the AI at its edges, and nothing is sent without a person's approval; version 2 is an agent with limits. The PRD and the roadmap came before any product code; the first milestone is a prototype that compares the AI with a simple baseline. No numbers until it measures them.
