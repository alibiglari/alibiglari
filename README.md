# Ali Biglari

Backend software engineer. C#, ASP.NET Core, Entity Framework Core, and Microsoft SQL Server.

Open to Germany and the EU. Visa sponsorship required.

## Proof

Personal samples. Not employer systems. None of them has production users.

### [ledger-api](https://github.com/alibiglari/ledger-api)

A single stored balance can drift when a write fails or a transfer is retried.

Each movement is a journal whose lines must sum to zero. An ASP.NET Core API, JWT, and xUnit tests hold that rule. The sample uses SQLite so the tests need no database server; it is not a SQL Server deployment.

### [payment-contexts](https://github.com/alibiglari/payment-contexts)

A merchant fee and a journal entry are different facts. One shared database would hide that.

Billing owns FeeCharge (requested, posted, rejected). The ledger owns JournalEntry (lines must sum to zero, one currency, and the line currency must match the account). The two hosts do not share a database or a domain project. The contract is HTTP POST /api/journals. Billing does not reference Ledger.Domain. A euro fee against euro accounts is posted and keeps a journal id. A dollar fee against those accounts is rejected and keeps no journal id. If the ledger does not answer, the fee stays requested. The talk track is [docs/presentation.md](https://github.com/alibiglari/payment-contexts/blob/main/docs/presentation.md).

### [retrieval-eval](https://github.com/alibiglari/retrieval-eval)

One printed answer does not show that a search change is an improvement.

A fixed set of questions, each with the document ids that count as relevant, scores a keyword baseline with precision at 3. The repo does not call a hosted model.

## How to read these

Start with the README. Then the tests. Then `docs/adr` if the repo has one.

The README states the problem and the decision. The tests show what is actually checked. The decision record says what was ruled out.

## Contact

[LinkedIn](https://www.linkedin.com/in/ali-biglari-659255261/)
