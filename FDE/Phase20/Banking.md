# Banking Domain (Transaction & Corporate Banking)

> [← FDE Index](../README.md) | [↑ Syllabus: Phase 20](../syllabus/Phase20.md)

Banking FDE work spans two connected domains: **Transaction Banking** (payments, cash and liquidity management, trade finance) and **Corporate Banking** (lending, deposits, treasury services, client onboarding). The FDE translates client operations into working software across core banking, payment hubs, TMS, and ERP systems.

## Transaction Banking
- **Payments:** domestic rails (RTGS, ACH, faster payments, UPI) and cross-border (SWIFT, correspondent banking); wire, card, account-to-account; value date and settlement finality.
- **Messaging:** SWIFT MT → ISO 20022 MX; `pain.001`/`pain.002`, `pacs.008/009`, `camt.053/054`; schema validation and translation at the edge.
- **Cash management:** pooling and concentration, cash forecasting, Nostro/Vostro accounts, payables/receivables, virtual accounts.
- **Liquidity:** intra-day positioning, funding, cash concentration structures.
- **STP & reconciliation:** straight-through processing, exception queues, statement-to-ledger matching, break aging, replay/resend safety.

## Corporate Banking & Treasury
- **Services:** corporate lending and syndication, deposits/accounts, guarantees, merchant services.
- **Treasury:** cash positioning/forecasting, funding, in-house banking, payment factories, FX exposure basics.
- **Systems:** TMS and ERP treasury modules (SAP/Oracle), host-to-host connectivity, master data (accounts, counterparties, users).
- **Trade finance:** letters of credit, guarantees, factoring, supply-chain finance, documentary exception handling.
- **Controls:** KYC/AML/sanctions, maker-checker, auditability, data residency.

## Banking Systems Landscape
- Core banking, payment hub, switch/router, TMS, ledger, AML/sanctions engine, channel layers.
- Integration seams: host-to-host, SFTP, MQ, REST/SOAP, ESB/iPaaS; SOA alongside microservices.
- Ledger primitives: double-entry postings, ledger vs. available balance, value date, reversals, fees/interest.

## FDE Application
- Trace a payment end-to-end (channel → hub → core → settlement) before proposing changes.
- Design for idempotent money movement, replay safety, and full audit lineage.
- Frame ROI in banker terms: STP rate, break rate, cash visibility, exception reduction, DSO.
- Productize field connectors into reusable payment/ledger adapters with versioned contracts and runbooks.

## Related
- [Syllabus: Phase 20](../syllabus/Phase20.md)
- [Syllabus: Phase 21 - Data Engineering & Business Analytics](../syllabus/Phase21.md)
- [Legacy & Enterprise Integration](../syllabus/Phase5.md)
- [SOAP](../Phase5/SOAP.md)
- [Microservices Architecture](../syllabus/Phase6.md)

---

> [← FDE Index](../README.md) | [↑ Syllabus: Phase 20](../syllabus/Phase20.md)
