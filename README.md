# Talupu

**A read-only door between AI agents and your Oracle, PostgreSQL or MySQL database.**

Point Claude Desktop, Cursor or any MCP agent at Talupu instead of straight at your database. Every query goes through rules you set: the agent sees only the tables, columns and rows its person is allowed to see, can't change anything, and every question is logged.

Works on Oracle 19c and 26ai, PostgreSQL and MySQL. No changes to your applications, and nothing in your database beyond a read-only login.

[Download](https://talupu.com/#download) · [Try it in your browser](https://talupu.com/#try) · [talupu.com](https://talupu.com)

![talupu init finds the sensitive columns, talupu doctor checks the setup](docs/init-doctor.png)

## What it stops

| | |
|---|---|
| **Writes of any kind** | Exactly one SELECT per request. No INSERT, UPDATE, DELETE, DDL, PL/SQL blocks, two statements in one, or a DELETE hidden inside a WITH clause. Queries run in a read-only transaction as a read-only login. |
| **Tables you didn't allow** | Nothing outside the allow-list, including system tables, other schemas and database links. |
| **Blocked columns** | SSN or date of birth never come back, and can't be used in WHERE, ORDER BY or a join to guess values either. Quoted, backtick and mixed-case spellings are caught. |
| **Masked columns** | Email and phone come back partly hidden (`p***@example.org`), and can't be unmasked through subqueries, UNION, functions or `SELECT *`. |
| **Numbers hiding in text** | SSNs and card numbers inside notes and tickets are replaced with `[REDACTED:SSN]`. |
| **Rows that aren't theirs** | Each person's agent sees only their rows: a sales rep their own customers, a manager their team, finance everything. Identity comes from your sign-in provider (Okta, Entra ID, Google). The rule holds through joins, subqueries and the agent's own WITH clauses. |
| **Runaway queries** | Row cap, statement timeout, and an optimizer cost ceiling checked before the query runs. |
| **Tricks** | Sleep, file reads, web calls, server variables, SQL hidden in comments, and functions called without parentheses on Oracle. |

Every decision goes to an audit log: who asked, allowed or blocked, why, and the query with its values stripped. Never the results.

## Set up in about 15 minutes

1. **Download** the program for Windows, Mac or Linux from [talupu.com](https://talupu.com/#download). It's one file; there's nothing to install.

2. **Point it at your database.** The connection string stays in an environment variable, never in a file.

   ```bash
   export TALUPU_DB_URL='oracle://user:password@db:1521/SERVICE'
   # postgres://user:password@db:5432/database   or   user:password@tcp(db:3306)/database
   ```

3. **Let it find what to protect.** `talupu init` reads the table structure and a sample of values (in memory only, never saved or shown), proposes what to block and mask, and lets you drop any of them. It writes the policy, a script for your DBA to create the read-only login, and the settings for Claude Desktop.

   ```bash
   talupu init
   ```

4. **Check it before any agent touches it.** `talupu doctor` confirms the login can only read, every protected column exists, and a count works while a DELETE, a blocked column and an unmasked read do not.

   ```bash
   talupu doctor --config talupu.yaml
   ```

5. **Connect your agent.** In Claude Desktop: Settings, Developer, Edit Config, then paste what `init` printed:

   ```json
   {
     "mcpServers": {
       "talupu": {
         "command": "/path/to/talupu",
         "args": ["serve", "--config", "/path/to/talupu.yaml"],
         "env": { "TALUPU_DB_URL": "the read-only login's connection string" }
       }
     }
   }
   ```

   The agent gets two tools: `list_tables` and `query`. A blocked query returns a plain reason the agent can act on, starting with "Blocked by Talupu".

## How it works

```mermaid
flowchart LR
  A["AI agent<br/>Claude Desktop, Cursor, ..."] -- "MCP" --> T["Talupu"]
  T -- "one read-only SELECT,<br/>the person's row rules applied" --> D[("Oracle / PostgreSQL / MySQL")]
  T --> L["Audit log<br/>(no values)"]
  I["Your sign-in provider<br/>Okta, Entra ID, Google"] -. "who is asking" .-> T
```

Talupu parses each query with a parser for that database (PostgreSQL's own parser; a strict parser for Oracle and MySQL that follows each server's quoting and comment rules and refuses anything it doesn't fully understand), checks it against the policy, runs it in a locked-down read-only session, then masks, scans and caps the result before the agent sees it.

## A policy

```yaml
database:
  engine: oracle
  url_env: TALUPU_DB_URL
  search_path: [crm]

tables:
  allow: [crm.*]

columns:
  block: [crm.customers.ssn, crm.customers.date_of_birth]
  mask:  [crm.customers.email, crm.customers.phone]

rules:                              # first match wins
  - name: Sales reps see their own book
    match: { groups: ["sales-*"] }
    rows:
      crm.customers: "owner_rep_id = :rep_id"
  - name: Finance sees everything
    match: { groups: [finance] }

default: deny
```

In the demo data, "how many customers do we have?" returns 66 for a sales rep, 446 for their manager and 2,000 for finance. An intern with no matching rule is refused.

## Tested by trying to break it

Talupu is tested in a lab that runs PostgreSQL 16, Oracle AI Database 26ai and MySQL 8.4 side by side. Scripted agents connect over MCP the way Claude Desktop does and try 71 attacks and everyday questions, each also sent in disguise: hidden comments, odd spacing, changed case, wrapped in subqueries.

- **6,660 checks, every one passed, no leaks:** ten rounds with four agents per person running at once.
- **Answers are checked, not only refusals:** a sales rep must get exactly their own 66 customers, compared with the database itself.
- **The tests were proven to fail:** protections switched off one at a time were each caught (a column left unblocked, real SSNs reaching the agent, a row rule that let a rep see everyone).
- **Median answer in 6 to 16 ms** under load. Refused queries never reach the database.

## Questions people ask

**Why not just use database permissions?**
Permissions decide which tables a login can read. They don't know which person is behind the agent, so every agent ends up sharing one login and one view of the data. They don't mask, don't redact numbers inside text, and don't stop a SELECT that runs for an hour. Talupu adds those, and still asks for a read-only login underneath as the floor.

**What about Oracle Deep Data Security?**
It's a strong feature built into Oracle AI Database 26ai. If all your data is on 26ai and your applications can pass each user's identity through Oracle's updated drivers, look at it. Talupu covers Oracle 19c, PostgreSQL and MySQL with one set of rules, sits in front of any MCP agent with no application changes, and adds free-text redaction, cost limits and an audit trail without values.

**What if someone tricks the agent with a prompt?**
Talupu doesn't rely on the model behaving. The rules are enforced on the SQL itself, so a tricked agent still can't read what the policy blocks or write anything at all.

**Does my data go anywhere?**
No. Talupu runs on your own machines, next to your database. An optional hosted dashboard receives audit events (decisions and query shapes with values removed), never data or results.

**Is it open source?**
No. Talupu is free to download and use during early access, under its [license](https://talupu.com/license). The open-source components inside it are listed with their licenses in `NOTICES.txt` in every download.

## License

Talupu is proprietary software from T2 Consulting LLC. It is free during early access under the [Talupu license](https://talupu.com/license). This repository holds documentation only; it contains no source code.

## Contact

Questions, problems or a demo: [hello@talupu.com](mailto:hello@talupu.com), or open an issue here.
