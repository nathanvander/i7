# Quadruple Entry Ledger for Inform 7

**Software design specification · Draft 0.1 · 22 December 2026 · Glulx**

An extension design for games where players can inspect the books. The host story supplies the economy and the player commands. QEL maintains signed balances and lets the author turn an accounting transaction into a physical object in the story.

### A visit to the bookkeeper

The bookkeeper picks up a blank slip and records a rent payment. She puts the slip into the posting machine and pulls the lever. If both parties’ books balance and the ledger has room, the same slip comes out stamped with a serial number. It falls into the basket, where the player can examine it.

If the machine refuses the slip, the bookkeeper can read the error and correct the draft. No money moves. Pulling the lever twice on a stamped slip cannot collect rent twice.

### Core design

| Decision | Consequence for the author |
| --- | --- |
| Transaction is a kind of thing | Each slip owns its posting lines. Several unfinished transactions can coexist. There is no pending-postings table. |
| Four ledger tables | Entities, Account Classes, Accounts and Account Names hold the permanent game state. A normal game save captures the ledger and slips together. |
| Bounded receipt history | Predeclare a pool of slips. Keep visible receipts intact until the host explicitly archives them for reuse. |
| Phrase-driven interface | The extension defines no custom rules or actions. The host calls phrases from its existing actions or optional machinery. |
| Glulx target | Use integer account keys and signed amounts in tenths. No SQL, Python runtime or external file is required for play. |

## Contents

- [Transaction slips and the basket](#transaction-slips-and-the-basket)
- [Four tables and ledger state](#four-tables-and-ledger-state)
- [Account number grammar](#account-number-grammar)
- [Commit, close and verify](#commit-close-and-verify)
- [Phrase reference for accounts](#phrase-reference-for-accounts)
- [Phrase reference for slips](#phrase-reference-for-slips)
- [Phrase reference for reports](#phrase-reference-for-reports)
- [Three transactions to try](#three-transactions-to-try)
- [Acceptance tests and release checks](#acceptance-tests-and-release-checks)

This is a design for `Quadruple Entry Ledger.i7x`. Phrase patterns express the proposed author interface. Exact Inform wording, interpreter behavior and memory use still require compilation and testing.

## Transaction slips and the basket

Define a ledger slip as a portable kind of thing. The author declares a finite supply before compilation. A transaction is one use of a slip. Its serial identifies that use, even after the physical object has been recycled.

| Property | Inform kind | Meaning and initial value |
| --- | --- | --- |
| Phase | slip phase | A kind of value with four choices — free, draft, committed and recyclable. Initially free. |
| Serial | number | Zero before commitment. Assign the next positive ledger serial on success. |
| Economic day | number | Host calendar value. Zero is a valid day. |
| Caption | text | A snapshot of the author’s description. Empty text is permitted. |
| Posting data | list of numbers | Initially empty. Append alternating account and signed amount, preserving input order. |
| Pinned | truth state | Initially false. A pinned receipt cannot be retired. |

### One list per slip

The first line occupies entries 1 and 2, the second occupies 3 and 4. For line i, read account at 2i − 1 and amount at 2i. Reject odd list lengths. Cap each draft at 32 lines, or 64 numbers. This avoids separate lists drifting out of alignment. No receipt stores a link to a mutable draft list.

### Safe reuse

Start with 64 slips for the prototype. A pool of 1,000 is a build option to benchmark. Allocation prefers free slips, then the oldest recyclable serial. Clear every field on reuse. Never reclaim a draft, a committed receipt or an object held by a character.

The host moves a receipt offstage before retiring it. Retiring ends lookup by serial. When the basket fills, the host can move the oldest eligible receipt offstage and retire it. If none qualify, return pool full and leave all receipts intact. Keep serials for long-lived references. A stored object reference can later point to a different transaction.

### Who operates the machine?

The core never moves a slip during commit. The host moves it to the basket only after success. The host may print the receipt during EXAMINE and call commit during PULL LEVER. Those story actions are optional. A simulation can keep every slip offstage.

## Four tables and ledger state

Column names below are logical names. Prefix Inform headings and global names with QEL to avoid clashes with story vocabulary. Reject duplicate keys. Capacities are suggested build settings, independent of the number of transactions played.

### Table of Entities — 99 rows

| Column | Kind | Use |
| --- | --- | --- |
| Entity ID | number | Unique 1–99. Display as two digits. Zero is reserved. |
| Entity name | text | Required display name. Names need not be unique. |

### Table of Account Classes — nine supplied rows

| Column | Kind | Use |
| --- | --- | --- |
| Class ID | number | Unique 10–99. First digit determines reporting group. |
| Class name | text | Default label and explanation for reports. |
| Normal side | ledger side | Debit or credit. Used for display only. |
| Code length | number | Exactly one of 6, 8 or 9 for each class. |
| Party policy | party policy | Required, optional or forbidden counterparty. |

Authors may continue this table at compile time. Validate all rows before use. A new class must follow its group’s reporting purpose. A contra account may have the opposite normal side.

### Table of Accounts — 1,000 rows

| Column | Kind | Use |
| --- | --- | --- |
| Account number | number | Unique positive key. Parse its components on demand. |
| Balance | number | Signed tenths. Zero on creation. Retain zero rows. |

### Table of Account Names — 200 optional labels

| Column | Kind | Use |
| --- | --- | --- |
| Named account | number | Unique valid account code. May precede first posting. |
| Account label | text | Custom display name. Empty input removes the row. |

### State outside the tables

Initialize last serial and last error code to zero, error text to empty, logging and monetary checks to false. The diagnostic destination belongs to the extension. The host supplies the slips. Initialize once on a new story and preserve state on restore.

## Account number grammar

Store a positive number. Render separators only for people. CC is the class, PP the counterparty and EE the entity keeping the books. An inserted LL is a lot from 01–99. An inserted III is an item from 001–999. Six, eight and nine digits fit in signed 32-bit storage.

| Form | Printed example | Stored number | Meaning |
| --- | --- | --- | --- |
| CC-PP-EE | 10-08-01 | 100801 | 01 holds currency issued by 08. |
| CC-PP-LL-EE | 60-09-11-01 | 60091101 | 01 owes lender 09 on lot 11. |
| CC-PP-III-EE | 21-07-001-08 | 210700108 | 08 holds item 001 issued by 07. |

### Default class definitions

| ID | Class name | Side | Digits | Party | Meaning of PP |
| --- | --- | --- | --- | --- | --- |
| 10 | Money | DR | 6 | Required | Mint, bank or other issuer |
| 20 | Other assets | DR | 6 | Optional | Debtor or issuer |
| 30 | Mortgages receivable | DR | 8 | Required | Borrower |
| 40 | Land | DR | 8 | Forbidden | Always 00 |
| 50 | Unsecured liabilities | CR | 6 | Optional | Creditor or 00 for aggregate |
| 60 | Mortgages payable | CR | 8 | Required | Lender |
| 70 | Equity | CR | 6 | Optional | Investor or 00 |
| 80 | Income | CR | 6 | Forbidden | Always 00 |
| 90 | Expenses | DR | 6 | Forbidden | Always 00 |

### Optional host classes for individual items

For the worked examples, add 21 Identified assets (DR, 9, optional), 51 Notes payable (CR, 9, required) and 71 Stock certificates issued (CR, 9, required). A car title can use 21-00-004-01. A share held as 21-09-002-06 pairs with 71-06-002-09. Classes 20, 50 and 70 remain six digits.

### Validation boundary

EE and each nonzero PP must exist in Entities. Reject a wrong width, unknown class, forbidden party or zero subject where a subject is required. The host decides whether lots or items exist. QEL accepts a valid reference to lot 11 before the game defines it.

## Commit, close and verify

### All checks precede any balance change

1. Require a draft with 1–32 complete lines. Reject zero amounts and invalid codes. Amounts are tenths. Positive means debit and negative means credit. Allow negative asset balances. Check that a new serial fits before incrementing.

2. Group by EE. Every participating entity must sum to zero. An internal adjustment needs at least two lines. An exchange between two entities needs at least four. Allow more participants. Do not require each receivable to match a payable.

3. Prepare temporary lists of distinct keys and final balances. Count each missing key once. Check available rows, arithmetic bounds and any issuer checks. Do not insert accounts during validation.

4. Apply the prepared values in one uninterrupted phrase. No input, output or host callbacks occur during this step. Assign the serial, advance the counter and mark the receipt committed. Only then attempt logging. Validation failure leaves all balances, rows and serials unchanged. This design does not guarantee disk crash recovery.

### Guarding the arithmetic

Stored amounts span −2,147,483,648 to +2,147,483,647 tenths. For sums, use high and low signed parts in base 10,000 and normalize after each addition. Check limits before converting back to a single number. Never negate the minimum directly. Report overflow when the requested result cannot fit.

### Closing the books

For each nonzero balance in classes 80–99 of one entity, post its opposite. Post the original signed sum to 70-00-EE, omitting a zero equity line. Split a required +2,147,483,648 into +2,147,483,647 and +1. Commit one slip. No activity means success without a new serial. If the close would exceed 32 lines, reject the entire operation.

### Optional monetary checks

For each issuer PP, the sum of all 10-PP-EE holdings plus 50-00-PP must equal zero. Check existing totals before enabling and validate changes on commit. Reserve the aggregate liability for issuance. The host authorizes the Mint and Central Bank. A forged but balanced issuance could pass the arithmetic check.

This test enforces supply in ledger units. If gold changes price, the host must track physical quantities separately. The extension never adds a historical journal.

## Phrase reference for accounts

Parentheses give each input name and Inform kind. Phrases with no parentheses take no inputs. Truth state means true or false. An instruction marked “none” has no return value. These are proposed patterns for the extension author.

### Setup and entities

| Phrase pattern | Returns | Contract |
| --- | --- | --- |
| `Initialize QEL` | truth state | Check classes and pool once. Never reset live books. |
| `Register entity (E, number) named (N, text)` | truth state | Insert a nonempty name. Reject duplicate or invalid IDs. |
| `Is entity (E, number) registered` | truth state | Test membership without inserting. |
| `Entity name of (E, number)` | text | Return its display name. |
| `Set issuer checks to (B, truth state)` | truth state | Verify before enabling, or disable. |
| `Set logging to (B, truth state)` | truth state | Request or disable diagnostic output. |

### Account construction and labels

| Phrase pattern | Returns | Contract |
| --- | --- | --- |
| `Account for class (C, number) party (P, number) subject (S, number) entity (E, number)` | number | Validate and pack fields. Use S = 0 for six digits. Return 0 on failure. |
| `Is valid account (A, number)` | truth state | Apply [Account number grammar](#account-number-grammar) without inserting. |
| `Class of account (A, number)` | number | Return CC. |
| `Party of account (A, number)` | number | Return PP, including zero. |
| `Subject of account (A, number)` | number | Return LL or III, or zero for basic. |
| `Entity of account (A, number)` | number | Return EE. |
| `Formatted account (A, number)` | text | Restore separators and padding. |
| `Does account (A, number) exist` | truth state | Test Accounts, ignoring labels. |
| `Name of account (A, number)` | text | Use label or class name and code. |
| `Name account (A, number) as (N, text)` | truth state | Insert or change label. Empty text removes it. No balance effect. |

### Example

Class 21, party 7, subject 1 and entity 8 produce 210700108. Read the subject as 1 and print the account as 21-07-001-08. This example requires the optional class 21.

## Phrase reference for slips

A ledger slip is a kind of thing. Lookup and allocation return an object so that nothing can indicate absence. The caller checks that the result is a ledger slip before passing it to another phrase.

### Create and stage

| Phrase pattern | Returns | Contract |
| --- | --- | --- |
| `Begin slip for day (D, number) called (T, text)` | object | Acquire and initialize a draft. Return nothing on exhaustion. |
| `Post (V, number) to (A, number) on (S, ledger slip)` | truth state | Append a nonzero signed line to a draft with room. |
| `Debit (A, number) credit (B, number) for (V, number) on (S, ledger slip)` | truth state | Require positive V and same EE. Append both lines or neither. |
| `Can commit (S, ledger slip)` | truth state | Check without changing the draft or balances. |
| `Commit (S, ledger slip)` | truth state | Recheck and apply [Commit, close and verify](#commit-close-and-verify). A rejected draft stays editable. |
| `Clear lines of (S, ledger slip)` | truth state | Clear draft lines for correction. Keep day and caption. |
| `Cancel (S, ledger slip)` | truth state | Erase an offstage draft. Release its slot. |

### Inspect and recycle

| Phrase pattern | Returns | Contract |
| --- | --- | --- |
| `Receipt numbered (N, number)` | object | Find a committed slip by serial. Return nothing if unavailable. |
| `Phase of (S, ledger slip)` | slip phase | Read lifecycle state. |
| `Serial of (S, ledger slip)` | number | Read stamp. Zero until committed. |
| `Line count of (S, ledger slip)` | number | Count draft or receipt lines. |
| `Account at (I, number) on (S, ledger slip)` | number | Read account at line I, starting at 1. |
| `Amount at (I, number) on (S, ledger slip)` | number | Read signed tenths at line I. |
| `Pin (S, ledger slip) to (B, truth state)` | truth state | Protect or release a committed receipt. |
| `Retire (S, ledger slip)` | truth state | Require an offstage, unpinned committed receipt. Mark recyclable. |

Read the day and caption as properties. The host must treat posting data as read-only. On any failed append, stop and correct or cancel the draft before attempting commit.

## Phrase reference for reports

| Phrase pattern | Returns | Contract |
| --- | --- | --- |
| `Balance of account (A, number)` | number | Signed tenths. A valid unused account reads zero without creation. |
| `Total of class (C, number) for entity (E, number)` | number | Sum signed balances of that class. |
| `Assets of entity (E, number)` | number | Signed sum of classes 10–49. |
| `Liabilities of entity (E, number)` | number | Negated sum of classes 50–69. |
| `Net worth of entity (E, number)` | number | Assets less liabilities, including effects of unclosed earnings. |
| `Close books for (E, number) on day (D, number)` | truth state | Close under [Commit, close and verify](#commit-close-and-verify). Leave any receipt offstage. Cancel an internally failed draft. |
| `Last QEL serial` | number | Latest stamp, initially zero. |
| `Verify QEL` | truth state | Check keys, codes, entity totals and any active issuer checks. |
| `Money text for (V, number)` | text | Group digits and print one decimal. Host supplies currency. |
| `Show trial balance for (E, number)` | none | Print codes, labels and actual debit and credit totals. |
| `Show receipt (S, ledger slip)` | none | Print day, serial, caption and committed lines. |
| `QEL error code` | number | Most recent operation status. |
| `QEL error message` | text | Explanation and offending key or entity. |
| `QEL log warning` | text | Latest diagnostic failure, separate from commit status. |

### Failure convention

Each operation except status readers clears the prior error. Failed calls set a code and message. Return false, zero, empty text or nothing by kind. Ordinary negative tests such as an unused valid account leave status 0. Check status immediately when zero is ambiguous.

0 success • 1 invalid code or value • 2 unknown reference • 3 duplicate key • 4 capacity • 5 invalid state or line • 6 unbalanced entity • 7 overflow • 8 issuer mismatch • 9 configuration error.

### Plain-text diagnostics

Default off. Append one tab-separated row per committed line with serial, day, line, account, signed tenths and caption. Replace tabs and newlines in captions with spaces. On detected failure disable logging and warn separately. A restore can repeat serials in an external log. Never replay it to set balances.

## Three transactions to try

Register 01 and 02 as players, 06 as Lord Blueblood, 08 as Central Bank, 09 as First National Bank and 10 as Mint. Treat these as separate examples. Each row below represents a pair of postings. All amounts are integer tenths.

### A rent slip for the basket

On day 35, the bookkeeper collects 10.0 from 01 for 02. The following author-facing sequence assumes the host checks each result and stops on failure.

```text
Begin slip for day 35 called "Rent on Wayback"   → S
Debit 900001 credit 100801 for 100 on S
Debit 100802 credit 800002 for 100 on S
Commit S
Show receipt S
```

The slip holds {900001, 100, 100801, −100, 100802, 100, 800002, −100}. Both player totals are zero. Currency merely moves between holders. At closing, 02 debits income 100 and credits equity 100. The original slip still shows the rent.

### Creation of 400.0 pieces of gold

| Participant | Debit | Credit | Units |
| --- | --- | --- | --- |
| Lord Blueblood | 10-10-06   Gold | 70-00-06   Equity | 4,000 |
| Mint | 90-00-10   Issuance expense | 50-00-10   Gold outstanding | 4,000 |

The Mint’s net worth falls by 400.0. A later gift of gold changes holders without changing the Mint’s outstanding amount. With issuer checks enabled, posting only the first row to an empty economy must fail even though Lord Blueblood balances.

### A player buys the mortgage on Wayback

Player 02 pays the bank face value for Player 01’s mortgage on lot 11. Assume an existing principal of 24.0 and enough cash. All three pairs must commit together.

| Participant | Debit | Credit | Units |
| --- | --- | --- | --- |
| Bank 09 | 10-08-09   Cash | 30-01-11-09   Old claim | 240 |
| Buyer 02 | 30-01-11-02   New claim | 10-08-02   Cash | 240 |
| Borrower 01 | 60-09-11-01   Old debt | 60-02-11-01   New debt | 240 |

The old debt and claim reach zero. The host changes the lender after success. Land account 40-00-11-01 is untouched. The borrower’s total debt is unchanged.

## Acceptance tests and release checks

Build a minimal Glulx test story with the extension and the entities on [Three transactions to try](#three-transactions-to-try). Use a tiny pool and reduced table capacities for failure tests. Before each rejected operation compare all original balances, occupied rows, serials and receipt contents with the resulting state.

| Test | Expected result |
| --- | --- |
| 01   Grammar | Round-trip [Account number grammar](#account-number-grammar) and test 999 as an item. Reject 000, zero lot, missing entity, wrong length, classes without definitions and a mortgage with PP = 00. Accept an undefined lot 11. |
| 02   Names | Read an unused account as zero. Set, replace and remove its label. No balance row appears. Exhaust label space and confirm unnamed accounts still work. |
| 03   Draft isolation | Interleave two slips. Clear one and verify the other. With one line left, reject a pair without appending its first line. |
| 04   Commit | Run [Three transactions to try](#three-transactions-to-try). Reject a second pull. Reject two lines split across entities that sum to zero globally. Permit a balanced internal entry and a negative cash balance. |
| 05   Capacity | Fill Accounts except one row. Two new keys must fail. Two lines using the same new key need only one slot. |
| 06   Arithmetic | Exercise both signed endpoints, one-unit overflow, large offsetting totals and minimum-value formatting. No wrapped total may pass validation. |
| 07   Basket | With two slots, hold one receipt and pin the other. Allocation fails. Retire one offstage, reuse it and confirm the old serial is unavailable and no old lines remain. |
| 08   Closing | Close income −100 and expenses +30. Equity changes by −70. Repeat without change. Force more than 32 lines and check full rejection. |
| 09   Restore and log | Save with a draft and a receipt. Change balances, restore and inspect both slips and the counter. Test with logging off and unavailable. Verify a logging failure cannot duplicate a payment. |
| 10   Deployment | Compile a host with no custom ledger rules. Test desktop and browser play. Compare 64 and 1,000 slips for memory, save size, speed and parser behavior before choosing capacity. |

### Implementation references

- [Writing with Inform §21.6 — Lists of objects](https://ganelson.github.io/inform-website/book/WI_21_6.html)
- [Writing with Inform §27.5 — A simple example extension](https://ganelson.github.io/inform-website/book/WI_27_5.html)

### Authorship note

This was written by ChatGPT 6.3 with extensive input from the programmer.
