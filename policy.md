There is one major part still missing that I think is actually **more important than Parts I–IV**.

Those parts describe **what** the system is.

Before building, we need to define **how the business actually works**. This is called **Business Rules**.

Without them, two developers will implement different behavior.

I'd make **Part V** entirely about the business rules and decision logic.

---

# Operational Ledger System

# Part V — Business Rules & Decision Engine

> Purpose: Define the immutable business rules that govern how operations affect the business. This document serves as the contract between the business domain and the software implementation.

---

# 18. Business Rules

## Philosophy

The system should never ask:

> "How should I update cash?"

Instead it should already know.

Every operation has predefined rules.

The user records **what happened**.

The system decides **what changes**.

---

# Rule 1 — Every Operation Must Balance

Every operation must affect at least one account.

Example

Cash Sale

```
Cash +500
```

Customer Withdrawal

```
Cash -5,000

Float +5,000
```

Expense

```
Cash -300
```

No operation should exist that changes nothing.

---

# Rule 2 — Operations Cannot Directly Edit Balances

Balances are never entered manually.

Only operations change balances.

Wrong

```
Cash = 45,000
```

Correct

```
Expense

-300
```

System computes

```
Cash = 44,700
```

---

# Rule 3 — One Operation, One Intent

An operation represents exactly one business event.

Wrong

```
Sale

Expense

Owner Withdrawal

(all together)
```

Correct

```
Cash Sale

Expense

Owner Withdrawal
```

Each operation has one purpose.

---

# Rule 4 — Money Never Appears or Disappears

Money always moves.

Example

Customer Withdrawal

```
Cash

↓

Float

↑
```

Bank Deposit

```
Cash

↓

Pending Bank

↑
```

Float Credit

```
Pending Bank

↓

Float

↑
```

---

# Rule 5 — Pending States Must Exist

Some operations are incomplete.

Example

Cash deposited today.

Float arrives tomorrow.

During this period

```
Cash ↓

Pending ↑
```

The system should never pretend the float already exists.

---

# Rule 6 — Corrections Never Delete History

Mistakes happen.

History remains.

Example

Wrong

```
Expense

500
```

Correction

```
Reverse Expense

+500
```

New Expense

```
300
```

---

# Rule 7 — Every Operation Has an Owner

Every operation records

* who performed it
* when
* where
* why (optional)

This supports auditing.

---

# Rule 8 — Every Operation Belongs to a Business Day

Nothing exists outside a business day.

Example

```
19 July

Expense
```

belongs to

```
Business Day

19 July
```

---

# Rule 9 — Closed Days Are Read Only

Once reconciliation completes

The day locks.

Changes require correction operations.

Never editing.

---

# Rule 10 — Every Account Can Go Negative Only If Allowed

Examples

Cash

Cannot go below zero.

Float

Cannot go below zero.

Customer Debt

Can increase.

Owner Capital

Can become negative depending on policy.

Each account defines its own rules.

---

# 19. Decision Engine

The Decision Engine determines how operations affect accounts.

Users never think about accounting.

They only choose an operation.

---

Cash Sale

```
Cash +

Inventory -

Revenue +
```

---

M-PESA Sale

```
Float +

Inventory -

Revenue +
```

---

Customer Withdrawal

```
Cash -

Float +

Withdrawal Fee +
```

---

Customer Float Top-up

```
Cash +

Float -
```

---

Expense

```
Cash -
```

---

Supplier Payment

```
Cash -

Supplier Debt -
```

---

Owner Investment

```
Cash +

Owner Capital +
```

---

Owner Withdrawal

```
Cash -

Owner Capital -
```

---

Bank Deposit

```
Cash -

Pending Bank +
```

---

Float Credit

```
Pending Bank -

Float +
```

---

Debt Collection

```
Cash +

Customer Debt -
```

---

Credit Sale

```
Customer Debt +

Inventory -

Revenue +
```

---

# 20. Validation Rules

Every operation must pass validation.

---

Cash Sale

Cannot sell

```
0

Negative

Missing items
```

---

Withdrawal

Cannot withdraw

more cash than available.

Cannot exceed float limits.

---

Float Top-up

Cannot top-up

more float than available.

---

Expense

Amount must be positive.

Category required.

---

Bank Deposit

Cannot exceed available cash.

---

Float Credit

Cannot exceed pending bank balance.

---

Owner Withdrawal

Cannot exceed available balance unless overdrafts are enabled.

---

# 21. Error Handling

The system should prevent mistakes before they happen.

Examples

```
Not enough cash.
```

```
Float balance too low.
```

```
Business day already closed.
```

```
Pending deposit not found.
```

```
Operation already processed.
```

---

# 22. Security Rules

Permissions should follow responsibilities.

Owner

Everything.

---

Manager

Everything except

Owner Capital

Business Settings

---

Cashier

Sales

Withdrawals

Top-ups

Expenses

No corrections.

---

Auditor

Read only.

---

# 23. Success Metrics

The system is successful when

The notebook disappears.

End-of-day reconciliation takes

less than

5 minutes.

Daily operations

less than

10 seconds.

Owner always knows

Cash.

Float.

Debts.

Pending deposits.

No calculator.

No paper.

---

# Final Architecture

```
Business

        │

Operations

        │

Decision Engine

        │

Ledger

        │

Accounts

        │

Reconciliation

        │

Reports

        │

Dashboard
```

## One refinement before implementation

There is one architectural enhancement I'd make beyond Parts I–V.

Instead of hardcoding rules like "Cash Sale" or "Withdrawal" in application code, define them as **operation policies**. Each operation type would have a policy that specifies:

* Which accounts are affected.
* The validation rules.
* Whether inventory is involved.
* Whether revenue is recognized.
* Whether receivables or payables change.
* Whether the operation can be reversed.

That turns the decision engine into a configurable framework. Adding a future operation—such as agency banking, Airtel Money, or another payment provider—becomes a matter of introducing a new operation policy rather than modifying existing logic, reducing the risk of regressions and making the system easier to maintain as it grows.
