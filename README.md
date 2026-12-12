# AI Integration in Finance | GreenThreads Portfolio

**Siobhan Alexander — Applied AI Integration in Business (AI.205), Fall 2026**

## Start here

This portfolio demonstrates how I use AI as an analyst: to expand analytical coverage, speed research and data work, surface exceptions, and communicate decisions while keeping evidence verification, judgment, and consequential decisions with people.

### The executive story

GreenThreads' Denver launch has a fixed **$450,000 budget**. Finance analysis found **$134,818.79** in recorded transactions across 55 rows. Within that total, **$3,962.30** was recorded to Launch Event; **$1,712.01 (43.2%)** is confirmed to conflict with the Finance coding policy, while **$2,250.29** requires invoice-level verification. Six transactions totaling **$65,461.90** exceed the documented $5,000 CFO-approval threshold, but the available transaction data does not establish whether the approvals occurred.

The recommendation is to continue Denver launch planning while using a **human-supervised Finance Exception Analyst** to screen transactions and require source verification before affected budget-line totals are used for additional spending decisions.

These findings are reporting/control findings, not demonstrated financial losses or realized savings.

## Portfolio deliverables

| Assignment | Deliverable | What it demonstrates |
| --- | --- | --- |
| **HW #1** | [Functional Brief](04_HW1_Functional_Brief_Finance.docx) | Workflow analysis, AI opportunity evaluation, risk and guardrail design |
| **HW #2** | [Document Intelligence](05_HW2_Document_Intelligence_Finance.docx) | Source comparison, invoice/policy analysis, evidence-based findings |
| **HW #3** | [Data Intelligence](06_HW3_Data_Intelligence_Finance.docx) | Data cleaning, transaction screening, financial calculations, executive communication |
| **HW #4** | [Project Instructions](Project_Instructions.md) + [Test Log](Test_Log.md) | Custom assistant design, break-testing, guardrails, human oversight |
| **HW #5** | [Executive Brief](https://docs.google.com/document/d/1MtufZHf13o2sEmVCtsZvsKSpjGgdEFGlaO8D9Extdv0/edit) | Executive decision support, cross-functional reconciliation, portfolio communication |

## How the work connects

**HW #1 → HW #2 → HW #3 → HW #4 → HW #5**

HW #1 identified transaction exception detection as a high-value Finance opportunity. HW #2 tested the workflow against invoices and policy and showed why source grounding matters. HW #3 validated 55 transactions, calculated the financial exposure, and established the rule **AI flags; Finance confirms**. HW #4 turned those lessons into a reusable assistant, then deliberately broke it and strengthened its guardrails. HW #5 translates the full workflow into an executive recommendation and cross-functional handoff.

## Featured solution: GreenThreads Finance Exception Analyst

The assistant screens GreenThreads Finance transactions for possible miscoding, duplicate records, unusual or material amounts, missing information, approval-threshold exceptions, and inconsistencies across transactions, budgets, policies, and Finance reporting.

It is designed to **flag and explain exceptions for human Finance review**, not replace Finance judgment or authority.

### Core guardrails

1. **Source grounding:** Use uploaded GreenThreads files as the primary source of truth.
2. **No invented numbers:** Never invent or estimate unsupported numbers.
3. **Status discipline:** Do not infer the operational meaning of labels such as `Pending` without an authoritative definition.
4. **Hypotheticals:** User-supplied assumptions remain clearly labeled as hypothetical.
5. **Verification:** Material findings must be traceable to a transaction, document, row, page, field, or calculation.
6. **Financial authority:** The assistant cannot authorize payments, change budgets, approve reclassifications, or make financial commitments.
7. **Role boundary:** The assistant stays within Finance and does not make non-Finance decisions.
8. **Human accountability:** Authorized Finance staff verify material findings before consequential action.

## Testing and limits

Three realistic Finance tasks held. Break testing exposed two failures: the assistant initially recommended **LoHi** outside the Finance role and initially presented a hypothetical `Pending` assumption as approved/committed spending. I added role-boundary and hypothetical-calculation guardrails and successfully retested both failures.

The result is intentionally not an autonomous financial decision-maker. Its value is in **coverage, traceability, prioritization, and faster first-pass analysis** while people retain evidence verification and decision rights.

## Supporting evidence

- [GreenThreads Case Brief](01_GreenThreads_Case_Brief.pdf)
- [Finance transaction dataset](02_GT_Finance_Spend_Transactions.csv)
- [Finance source documents and FIN-02 policy](03_Finance_Source_Documents.pdf)

## Professional approach

I use AI to expand analytical coverage and speed business analysis while maintaining evidence verification, context, judgment, and human accountability. My work demonstrates business workflow improvement, financial analysis, document intelligence, Excel/Google Sheets, AI assistant evaluation, executive communication, and responsible AI governance.

This portfolio uses simulated academic business records. It documents analytical work and proposed controls, not an implemented commercial engagement or measured financial savings.

## Repository contents

- `README.md`
- `01_GreenThreads_Case_Brief.pdf`
- `02_GT_Finance_Spend_Transactions.csv`
- `03_Finance_Source_Documents.pdf`
- `04_HW1_Functional_Brief_Finance.docx`
- `05_HW2_Document_Intelligence_Finance.docx`
- `06_HW3_Data_Intelligence_Finance.docx`
- `Project_Instructions.md`
- `Test_Log.md`

## Detailed HW #4 documentation

The repository retains the detailed HW #4 assistant instructions, knowledge-file list, test prompts, break-test results, guardrail changes, and governance notes in `Project_Instructions.md` and `Test_Log.md`.
