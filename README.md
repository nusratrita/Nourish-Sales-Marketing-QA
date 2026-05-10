# Nourish Sales & Marketing — QA Showcase

QA, requirements, and UX work on **Nourish Sales & Marketing**, a web-based procurement and payment workflow system built for **Nourish Bangladesh** at **Right Brain Solution Ltd**.

**Engagement:** October 2023 – March 2024 (6 months)

> The product is proprietary client software. This repo is a public summary of the QA scope, methodology, and broader contributions.

---

## About the Product

A **web-only** sales-and-procurement platform that automates Nourish's end-to-end purchasing workflow — from raising a requisition, through multi-step internal approvals, into vendor management, delivery, goods receipt, and finally a complete payment ledger.

Designed for use by multiple internal roles (requesters, approvers, finance, procurement, vendors-facing staff), with **role + permission-based access** controlling what each user can see and do.

### End-to-End Workflow Tested

1. **Requisition creation** — user raises a request for a product/service
2. **Multi-step approval chain** — request moves through approvers in order; each step gates the next
3. **Vendor section** — once approved, the requisition is matched against vendors and a purchase amount is set
4. **Delivery management** — track shipments from vendor to Nourish
5. **Multi-step goods receipt** — products are received and verified across multiple stages (partial deliveries, quality checks, final acceptance)
6. **Payment ledger** — full payment process tracked end-to-end, with running ledger of vendor balances, paid/pending amounts, and reconciliation

### Access Control

- **Role-based access** — each user role sees only the parts of the workflow relevant to them
- **Permission-based access** — fine-grained permissions on top of roles for specific actions (raise, approve, edit vendor, release payment, view ledger, etc.)

---

## My Role

Manual QA + requirements + light design + UX — bridge between the Nourish client and the development team for the full 6-month engagement.

### What I covered
- **Requirements gathering** — direct conversations with the client to capture exactly how each step of the procurement and payment flow should work, including edge cases the client hadn't fully thought through
- **Rough designs & wireframes** — translated the multi-step approval, delivery, and payment flows into screen-level sketches before development started
- **Acceptance criteria for developers** — wrote out conditions, business rules, and corner cases for every step (who can approve at which stage, what happens on rejection, partial deliveries, payment reversals, etc.)
- **Functional QA** — tested every release against the agreed criteria
- **Approval-chain testing** — verified each step of the multi-step workflow gates correctly, that skipping/bypassing isn't possible, and that rejection flows behave correctly
- **Permission-matrix testing** — verified role-based and permission-based visibility on every screen and action
- **Vendor & delivery flow** — tested vendor assignment, partial deliveries, multi-stage receipt, and reconciliation
- **Payment ledger testing** — verified ledger entries, balance calculations, paid/pending states, and audit trail integrity
- **UX improvements through testing** — flagged usability issues during testing and proposed UX fixes
- **UAT & post-release support** — final acceptance + handled client-reported issues after go-live

---

## Testing Toolkit

| Area | Tools |
|------|-------|
| Bug tracking & task management | Trello |
| Test case management | TestRail, Excel |
| API testing | Postman |
| Communication | Direct client meetings, email |

---

## Testing Types Performed

- **Functional testing** — every requisition, approval, vendor, delivery, and payment screen
- **Workflow / state-transition testing** — multi-step approvals, multi-step goods receipt, payment lifecycle
- **Regression testing** — full pass before each release
- **Smoke testing** — quick health checks on each build
- **Permission / role-based access testing** — what each user role and permission combination can see and do
- **Negative testing** — invalid approvals, out-of-sequence actions, rejected requisitions, partial payments
- **UAT** — final sign-off before pushing changes to production
- **Post-release support testing** — client-reported issues and hotfix verification

---

## Sample Areas of Focus

- **Approval-chain integrity** — requisitions can't skip steps; rejection at any stage routes back to the right user
- **Vendor matching** — correct vendor list shown based on requisition type / category
- **Multi-step delivery & receipt** — partial deliveries, quality-check failures, re-deliveries
- **Payment ledger accuracy** — ledger entries match underlying purchase orders, balances reconcile
- **Permission edge cases** — users with mixed permissions, role changes mid-workflow
- **Audit trail** — every state change traceable to a user and timestamp
- **Data integrity across modules** — requisition → vendor → delivery → payment numbers all stay consistent

---

## Contact

**Nusrat Rita** — QA / SDET
- Email: nusratrita00@gmail.com
- GitHub: [@nusratrita](https://github.com/nusratrita)

---

*Nourish Sales & Marketing is proprietary client software built by Right Brain Solution Ltd for Nourish Bangladesh. This repository is a personal portfolio summary and contains no source code or confidential client data.*
