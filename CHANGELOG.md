# CHANGELOG

All notable changes to CanteenLedgr will be documented in this file.

---

## [2.4.1] - 2026-04-30

- Fixed a nasty edge case where purchase limit resets weren't firing correctly at the weekly rollover boundary for inmates on commissary restriction status — this was causing overages that audit logs were catching (#1337)
- Vendor PO reconciliation now handles partial shipment line items without blowing up the expected-vs-received diff report
- Minor fixes

---

## [2.4.0] - 2026-03-14

- Overhauled the contraband pattern flagging engine to support configurable rule weights per facility; the old hardcoded thresholds were getting complaints from two different state DOC clients with very different security classifications (#892)
- DOC inspection report templates updated to match the revised audit format that a few states rolled out earlier this year — existing exports were technically fine but inspectors kept asking for the new layout anyway
- Inmate account balance ledger now correctly prorates holds when a purchase order is only partially fulfilled by the vendor, instead of locking the full estimated amount until close-out (#441)
- Performance improvements

---

## [2.3.2] - 2025-11-03

- Patched the facility management system sync so it doesn't duplicate intake records when the FMS sends the same admit event more than once (turns out this happens more than I thought)
- Fixed broken PDF generation for the daily transaction summary when the commissary roster exceeds ~800 inmates — was a memory thing, should be fine now

---

## [2.3.0] - 2025-08-19

- Big one: added multi-facility support under a single org account, including per-facility purchase limit schedules, separate vendor catalogs, and consolidated cross-facility reporting for regional administrators (#788)
- Vendor procurement workflow now supports three-way matching against the original PO, receiving slip, and invoice before flagging for payment approval — this came up in basically every enterprise conversation I had this spring
- Tightened up session handling for the audit log viewer; read-only inspector accounts were occasionally able to trigger a re-export if they clicked fast enough, which is obviously not ideal
- Performance improvements on the roster search, especially for facilities with high turnover