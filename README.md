# RFQ Automation: Case Study

Turn a customer's **Request for Quotation (RFQ) email** into a **priced draft quotation** in seconds, with a human reviewing anything the system is not sure about.

> This repository is a showcase: it explains the problem, the process and the solution, with a sample input and output on fictional data. The source code is private. The working system runs on local LLMs.

---

## 1. The problem

In many trading and supply companies, RFQs arrive by email in free text, each customer writing differently:

```
1. Safety helmets white - 150 pcs
- 40 x 32A circuit breakers
PVC pipe 2" 6m : 120
```

A sales coordinator then has to read the email, find each item in the product list, check stock, calculate prices and VAT, and type a reply. That is slow, repetitive, and easy to get wrong when the team is busy, and slow replies lose deals.

## 2. Process analysis (as-is vs. to-be)

| Step | As-is (manual) | To-be (automated) |
|---|---|---|
| Read the email | Coordinator reads every RFQ | Email parsed automatically |
| Identify items and quantities | Copied by hand | Extracted by rules or a local LLM |
| Find products | Search the catalog item by item | Fuzzy-matched to catalog SKUs |
| Check stock | Separate lookup | Checked during matching |
| Price and VAT | Spreadsheet or calculator | Calculated (15% VAT) |
| Write the reply | Typed from scratch | Draft generated, ready for review |
| Exceptions | Often missed | Flagged: no match, out of stock, partial stock |

**Key business rule:** nothing is sent automatically. Every quote is a draft, and any line the system is unsure about marks the whole draft **NEEDS REVIEW**.

## 3. The solution

```mermaid
flowchart LR
    A[RFQ email] --> B[Intake<br/>sender, subject, body]
    B --> C[Extract<br/>items + quantities]
    C --> D[Match<br/>catalog + stock]
    D --> E[Price<br/>subtotal + VAT]
    E --> F{All lines<br/>matched?}
    F -- yes --> G[Draft: READY TO SEND]
    F -- no --> H[Draft: NEEDS REVIEW]
    G --> I[Human approves and sends]
    H --> I
```

### How each stage works

| Stage | What happens |
|---|---|
| **Intake** | The incoming email is read into sender, subject and body. |
| **Extract** | Requested items and quantities are pulled from free text, whatever format the customer used (numbered lists, "x 150", "qty: 75", "item : 120"). A local LLM handles the messy cases. |
| **Match** | Each item is matched to a product SKU in the catalog, tolerating different wording ("hi-vis vests" = "High Visibility Safety Vest"), and stock is checked. |
| **Price** | Unit prices, line totals, subtotal and 15% VAT are calculated. |
| **Review gate** | If every line matched and is in stock, the draft is marked READY TO SEND. Otherwise it is marked NEEDS REVIEW and the problem lines are explained. |
| **Human approval** | A person checks the draft and sends it. Nothing goes out automatically. |

### Design choices

- **Human in the loop:** the system drafts, people decide. This keeps trust high while the team gets used to automation.
- **Local LLM:** customer emails and prices never leave the company's own machines.
- **Exceptions first:** the most valuable output is not the easy lines but the flagged ones, because that is where manual quoting usually goes wrong.

## 4. Sample result

Input: [`examples/sample_rfq_email.txt`](examples/sample_rfq_email.txt). Full output: [`examples/sample_draft_quote.md`](examples/sample_draft_quote.md).

> **Draft reply [NEEDS REVIEW]**
>
> | # | Requested | Matched product | Qty | Unit price | Total | Note |
> |---|---|---|---:|---:|---:|---|
> | 1 | copper cable 4mm (100m) | Copper Cable 4mm 100m Roll (ELC-CBL-10) | 10 | 610.00 | 6,100.00 |  |
> | 2 | 32A circuit breakers | Circuit Breaker 32A Single Pole (ELC-BRK-11) | 40 | 48.00 | 1,920.00 |  |
> | 3 | LED panel 60x60 | LED Panel Light 60x60 40W (ELC-LED-12) | 75 | 95.00 | 7,125.00 |  |
> | 4 | 4-way extension cords 5m | Extension Cord 4 Way 5m (ELC-EXT-13) | 20 | 55.00 | - | currently out of stock, we will confirm lead time |
> | 5 | Solar inverter 5kW | - | 2 | - | - | not in our catalog, our team will check and revert |
> |  |  |  |  | **Subtotal** | **15,145.00** |  |
> |  |  |  |  | VAT 15% | 2,271.75 |  |
> |  |  |  |  | **Total (SAR)** | **17,416.75** |  |

The out-of-stock item and the unknown item are caught and flagged instead of being quoted wrongly.

## 5. Business value

- **Faster response:** a draft quotation is ready seconds after the email arrives, instead of after manual lookup and typing.
- **Fewer errors:** prices, VAT and totals are calculated, not typed.
- **Exceptions surface early:** unknown or unavailable items are flagged for a person instead of slipping through.
- **People stay in control:** the system drafts, a person approves.
- **Data stays in-house:** the optional LLM step runs locally, so customer emails never leave the company.

## About this repository

This is a case study, not a code release.

All companies, people, emails, products and prices in this repository are fictional and for demonstration only.

## Author

**Abdulmajeed Almalki** · AI & Automation · Business Analysis
[GitHub](https://github.com/MjeedMalki) · [LinkedIn](https://www.linkedin.com/in/mjeedmalki)

© 2026 Abdulmajeed Almalki. All rights reserved. Shared for portfolio purposes only.
