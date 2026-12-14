# Awesome-Procurement-Spend-Management

# Top Procurement & Spend Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Source-to-Pay, Spend Analytics & Self-Hosted Procurement Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Procurement & Spend Management**. These tools help organizations control purchasing—from requisition and RFQ through purchase orders, receiving, and invoice matching—while surfacing where money is actually going across suppliers, categories, and business units.

**Examples** include SAP Ariba, Coupa, Zip, Jaggaer, GEP SMART, Ivalua, Zycus, Tipalti, Procurify, Ramp, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but ERP-centric open-source presence**. The most complete self-hosted procurement capabilities come from **open-source ERPs**—**ERPNext**, **Odoo**, **Apache OFBiz**, **iDempiere**, **Dolibarr**, **metasfresh**, and **Tryton**—rather than standalone procurement suites . **Fincas** offers a modern Django-based commerce and back-office platform with purchase orders, receiving, and a double-entry ledger . **VendorBridge** and **VendSync** demonstrate full procurement lifecycle workflows (RFQ → quotation → approval → PO → invoice) in self-hosted stacks . For **spend analytics specifically**, **Enterprise-DNA-OS** provides database-plus-AI-agent approaches for spend analysis and purchasing . The gap versus SaaS is depth: no open-source project matches SAP Ariba's supplier network or Coupa's spend intelligence out of the box, and most require significant configuration or custom development.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[SAP Ariba](https://www.ariba.com/)**  
  The benchmark enterprise procurement network, combining sourcing, contracts, purchasing, and supplier management with a vast supplier network. Deep integration with SAP ERP and broad category coverage.

- **[Coupa](https://www.coupa.com/)**  
  Business spend management platform covering procurement, invoicing, expenses, and treasury. Strong on spend visibility and savings tracking; widely adopted by mid-market and enterprise companies.

- **[Zip](https://ziphq.com/)**  
  Intake-to-procure platform that orchestrates purchase requests, approvals, and vendor management across existing ERP and procurement systems. Positioned as a modern front door for procurement.

- **[Jaggaer](https://www.jaggaer.com/)**  
  AI-powered procurement and supplier management platform serving 1,400+ enterprises, managing $2.9 trillion in annual spend and connecting 13 million suppliers globally. Exposes REST APIs for sourcing, contracts, and supplier management .

- **[GEP SMART](https://www.gep.com/)**  
  Unified procurement platform covering sourcing, contracts, purchasing, and spend analytics; positioned for enterprises wanting end-to-end source-to-pay.

- **[Ivalua](https://www.ivalua.com/)**  
  Enterprise AI-powered procurement platform offering unified source-to-pay for all categories of spend and suppliers. Exposes a REST API built on open standards supporting JSON and XML .

- **[Zycus](https://www.zycus.com/)**  
  Procurement suite with sourcing, contract management, and spend analytics; positioned for enterprises wanting AI-assisted procurement workflows.

- **[Tipalti](https://tipalti.com/)**  
  Accounts payable automation with supplier onboarding, invoice processing, and global payments; complements procurement workflows with payables execution.

- **[Procurify](https://www.procurify.com/)**  
  Cloud e-procurement software-as-a-service aimed at making purchasing easy and compatible across operating systems .

- **[Ramp](https://ramp.com/)**  
  Finance automation platform combining corporate cards, expense management, and procurement controls; positioned for companies wanting spend control without a full procurement suite.

## Open-Source GitHub Projects

- **[ERPNext Procurement](https://github.com/frappe/erpnext)**  
  Open-source ERP (GPL-3.0) with **material requests, RFQs with a supplier portal, and scorecards** in one system . Multi-level workflows and budget controls are documented. Frappe Cloud hosting from $5/month; 14-day trial available. **Best for**: SMBs wanting procurement inside a complete open-source ERP with a path to managed hosting.

- **[Odoo Purchase](https://github.com/odoo/odoo)**  
  Open-source ERP (LGPL-3.0) with purchase orders, approvals, receiving, and supplier invoices. Two-step approval with optional third above an amount threshold . Odoo Community is free to self-host; hosted plans start around $20/user/month . **Best for**: organizations wanting modular procurement alongside CRM, inventory, and accounting.

- **[Apache OFBiz](https://github.com/apache/ofbiz-framework)**  
  Open-source ERP (Apache-2.0) where purchasing is driven by MRP and stock requirements. Java-based; self-hosted only with no paid edition from the project . **Best for**: Java teams and integrators building ERP where purchasing is tightly coupled to manufacturing and inventory.

- **[iDempiere](https://github.com/idempiere/idempiere)**  
  Open-source ERP (GPL-2.0) with requisitions, purchase orders, and three-way matching. Purchasing is documented mainly in a wiki and source code . **Best for**: implementers and multi-entity firms wanting full ERP procurement without vendor lock-in.

- **[Dolibarr ERP CRM](https://github.com/Dolibarr/dolibarr)**  
  Open-source ERP/CRM (GPL-3.0) for small and mid-sized firms wanting POs, approvals, receiving, and supplier invoices in one modular app . Third-party hosting and paid add-ons available on DoliStore. **Best for**: SMBs wanting a lightweight, modular procurement and ERP stack.

- **[metasfresh](https://github.com/metasfresh/metasfresh)**  
  Open-source ERP (GPL-2.0) for DACH food, wholesale, and horticulture firms needing batch-tracked receiving. Deviations flagged for approval on invoices; vendor SaaS from EUR 79–99/user/month plus hosting . **Best for**: DACH-region firms with batch-tracking and receiving requirements.

- **[Fincas](https://github.com/Logos-Flux/fincas)**  
  Open-source commerce and back-office platform (MIT, beta) built on Django. Includes **purchase orders and receiving**, multi-warehouse stock, quotes/orders, invoicing, double-entry ledger, CRM, and a REST API with OpenAPI 3 schema . One company per instance. **Best for**: teams wanting a modern Python/Django procurement and back-office foundation they can extend with plugins.

- **[VendorBridge](https://github.com/Dhruv3595/VendorBridge)**  
  Full-stack procurement and vendor management ERP (Node.js + PostgreSQL + React) covering **vendor management, RFQ processing, quotation comparison, approval workflows, purchase order generation, invoicing, and procurement analytics** . Demo accounts for Admin, Officer, Manager, and Vendor roles. **Best for**: teams wanting a working RFQ-to-invoice reference implementation with role-based access.

- **[VendSync (BidFlow)](https://github.com/RavalMunjal/VendSync)**  
  Full-stack procurement and vendor management ERP (React + Node.js + MongoDB) digitizing **RFQ creation → quotation comparison → approval → PO → invoice** with real-time analytics and audit trail . Built for the Odoo x Ksv Hackathon 2026. **Best for**: developers wanting a modern JavaScript stack reference for procurement workflows.

- **[Enterprise-DNA-OS Spend Analysis for Claude Code](https://github.com/Enterprise-DNA-OS/spend-analysis-for-claude-code)**  
  MIT-licensed spend analysis system that is **just a database and Claude Code** . Answers questions like supplier concentration, price variance, missing PO references, duplicate invoice lines, and data freshness—with traceable numbers and 36 CLI commands. Uses PGlite or Postgres. **Best for**: teams wanting spend analytics with AI-agent access to a database they own.

- **[Enterprise-DNA-OS Purchasing for Claude Code](https://github.com/Enterprise-DNA-OS/purchasing-for-claude-code)**  
  MIT-licensed purchasing system with **purchase orders, receipts, invoice differences, and budget commitments in a database you own** . 34 CLI commands and 35 slash recipes for weekly purchasing jobs: approvals, late deliveries, invoice matching, budget headroom. **Best for**: purchasing administrators wanting AI-agent-driven purchasing workflows without a SaaS platform.

### Additional Strong Open-Source Options

- **InvenTree** — Open-source inventory management (MIT) for engineering teams buying many parts from many suppliers. Documents no purchase approval workflow . **Best for**: parts-heavy purchasing alongside inventory tracking.
- **Tonoplast** — Open-core reconciliation engine (MIT Community) that harmonizes supplier ASNs, inventory, and dispatch spreadsheets into verified stock truth using DuckDB . **Best for**: manufacturers reconciling inbound supplier dispatches with POs.
- **mcp-supplier (zavora-ai)** — Supplier Relationship Management platform modeled as a general SRM/procurement backbone (à la SAP Ariba/Coupa/Jaggaer) with gated PO creation, supplier qualification, scorecards, and risk monitoring . **Best for**: AI-agent-driven supplier management with governance controls.
- **Tryton** — Open-source ERP (GPL-3.0) with procurement modules; listed among OSI-approved procurement options . **Best for**: teams wanting a modular, Python-based ERP alternative.

**Frameworks for building custom systems**: For **procurement inside a complete ERP**, **ERPNext** (material requests, RFQs, supplier portal) or **Odoo** (POs, approvals, receiving) are the primary open-source choices . For **a modern Django foundation with purchasing and ledger**, **Fincas** provides purchase orders, receiving, and double-entry accounting . For **a working RFQ-to-invoice reference implementation**, **VendorBridge** or **VendSync** demonstrate the full workflow . For **spend analytics with AI-agent access**, **Enterprise-DNA-OS** provides database-plus-agent approaches . None of these match SAP Ariba's supplier network or Coupa's spend intelligence out of the box—open-source gives you workflow and data ownership, not the network effect.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source procurement comes from ERPs, not standalone suites**: As one comparison notes, open-source procurement software "comes from open-source ERPs, not standalone procurement suites" . ERPNext, Odoo, OFBiz, iDempiere, Dolibarr, metasfresh, and Tryton are ERP platforms where purchasing is one module. Fincas, VendorBridge, and VendSync are closer to standalone procurement but are newer or narrower.
- **Approval workflows vary significantly**: InvenTree documents no purchase approval workflow; Apache OFBiz documents no employee requisition form; Dolibarr documents no requisition workflow or bid comparison . ERPNext documents multi-level workflows and budget controls; Odoo documents two-step approval with optional third above an amount threshold . Verify approval capabilities against your controls requirements.
- **Open source removes the license fee, not the cost**: Hosting, implementation, upgrades, and support remain. Only metasfresh, Frappe, and Odoo publish prices for their hosted services .
- **AI-agent procurement systems are emerging**: Enterprise-DNA-OS and mcp-supplier demonstrate database-plus-agent and MCP-server patterns for procurement . These are early-stage patterns—evaluate governance, audit trails, and approval gates before production use.

---

**Made for procurement leaders, finance teams, and developers evaluating source-to-pay and spend management infrastructure.**  
Let's be honest about the gap between enterprise procurement networks and open-source ERP modules.
