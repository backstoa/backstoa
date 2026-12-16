# Backstoa

## Mission

Backstoa runs the back office of a small business: books, payments, procurement, the website, social media and the growth plan. The owner decides; agents do the work, and a person approves every action that spends money, publishes or enters the books. It starts with the books, the record every other part writes to: a Beancount ledger under git where every figure traces to a document and every change names its approver. A book belongs to a company, a self-employed person or a private individual, and one person may hold or keep many. A common core (books, documents, contacts, the approval gate, channels) carries plugins for each kind of work, trade and country.

## Users

- U-1: The owner of a small business or a self-employed person, who decides and approves while agents do the back-office work
- U-2: The bookkeeper who keeps the owner's books, often for many companies and people, and wants to stop typing entries by hand

## Goals

- G-1: A month of a real company's books is kept in Backstoa beside its current system, the bookkeeper working only through uploads, forms and approvals. Check: for that month, bean-check passes with the current system's closing balances as balance assertions, and the git log shows no entry the bookkeeper wrote as raw ledger text. By: 2027-02-28
- G-2: The first trade for a trade plugin is chosen from interviews with owners in at least three trades. Check: a decision record in the venture OS names the trade and cites at least nine interviews with their hours and money spent on the back office. By: 2027-03-31

## Non-goals

- N-1: Filing returns or accounts with the authorities: Backstoa prepares, a person files
- N-2: Spending money, publishing or entering the books without a person's approval
- N-3: A ledger format of its own: the books stay plain Beancount that Fava and bean-check read
- N-4: Household budgeting and investment analytics in the core

## Quality bar

- Q-1: Every entry traces to its source document or to the person who entered it, and every approved change is a commit naming its approver
- Q-2: The agent proposes and code checks: balances, amounts and VAT are computed by code, never by the model
- Q-3: A plugin never writes to the books or acts on its own: it declares what it reads and which actions it takes with their danger level, and its money, publishing and ledger actions pass the core's approval gate as drafts
- Q-4: A book's documents go to a model provider only where its owner allowed it
- Q-5: No real company's or person's books or documents in this repository
- Q-6: An approval re-checks every condition when it is given and runs the action once, as the approver; an action's danger level is fixed in code, and no setting or record lowers it. A draft never changes once made (a correction replaces it) and lapses when its document changes or after a set time
- Q-7: A month is never reported closed or clean while an intake channel (mail, bank statements, uploads) is stale or failing: an empty month is a stopped intake until shown otherwise
- Q-8: Agent spending on a book has a monthly ceiling checked before every model call, and every run records its model, tokens and cost

## Decisions

- D-1: Where the books live (2026-12-16). The books are plain Beancount text under git, one ledger per book, and the source of truth; everything else the product keeps lives in a database
  - Nobody edits the ledger by hand in normal work: entries are written only through a CLI that validates them, shows a dry run and gives each entry a stable id in its metadata
  - One writer per ledger: an agent's draft waits in the database until it is approved, then a single service renders it to text, runs bean-check and commits it as the approver (Q-1, Q-6). This removes concurrent writes and the need for transactions in the text
  - The database (SQLite to start) holds the application state: people and access, documents, drafts, the approval queue and channel health. A parsed copy of the ledger may sit there as an index for fast queries, rebuilt from the text and never edited directly
  - Why text over a database for the books: the approval gate becomes a readable diff and git is the audit log; bean-check gives double entry, balance assertions and account lifetimes for free, and BQL and Fava give reports and a UI; the owner can take the files and leave (N-3). A database alone would mean rebuilding that accounting core and audit trail
  - Alternatives looked at. Ledger and hledger: the same plain-text model, with a less strict format and no Python ecosystem; no reason to switch. Formance Ledger (MIT) and Blnk (Apache 2.0): ledger servers with an API and concurrent writes, built for balances and payments rather than bookkeeping, with no financial statements or VAT and no readable diff; candidates for the later payments and bank goals, not for the books. Bigcapital (AGPL-3.0), GnuCash, LedgerSMB, Odoo: full small-business accounting apps, useful as a reference for what a bookkeeper expects (invoices, VAT, bank reconciliation), but competitors rather than a foundation, and an agent would work through their API with their own audit instead of a diff and a commit
