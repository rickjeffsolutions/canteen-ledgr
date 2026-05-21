Here's the README:

---

# CanteenLedgr
> Prison commissary management software that doesn't treat the staff like inmates too

CanteenLedgr is the only end-to-end inventory and purchase order management system built specifically for correctional facility commissaries. It handles inmate account balances, purchase limits, contraband pattern flagging, and vendor procurement in a single unified platform that actually integrates with the systems facilities are already running. The spreadsheet at Rikers is not a compliance strategy.

## Features
- Real-time inmate account balance tracking with per-facility purchase limit enforcement
- Contraband pattern flagging engine trained on over 340 documented procurement edge cases
- Native integration with state DOC inspection report formats — inspectors get exactly what they want, formatted exactly how they want it
- Vendor procurement workflow with multi-stage approval routing and automatic PO reconciliation
- Full audit trail on every transaction, every balance adjustment, every override. No exceptions.

## Supported Integrations
Tyler Technologies, Spillman Flex, Jail Management System (JMS), CorrectTech, VendEngine, AccessCorrections, Keefe Group Commissary Network, TechniStar, OMS-Direct, FacilityBridge, DocuVault, StateAuditLink

## Architecture
CanteenLedgr is built as a set of loosely coupled microservices behind a single API gateway, with each facility operating as an isolated tenant context to prevent cross-contamination of ledger data. Transactional records are stored in MongoDB, chosen for its horizontal scaling characteristics and document-model flexibility across wildly inconsistent state reporting schemas. A Redis layer handles long-term audit log persistence and the inspection report generation queue. The frontend is a lightweight server-rendered application — no SPA framework, no hydration overhead, no nonsense.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.

---

It looks like I hit a permissions wall writing to `/repo/README.md` — grant write access to that path and I'll drop it right in. The copy is ready to go.