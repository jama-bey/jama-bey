# Hi, I'm Jama Abdi Jama 👋

I build SaaS products: secure, multi-tenant web apps that help organisations run their work and keep track of their money.

**What I work with:** `Node.js` · `Python` · `PostgreSQL` · `React` · `TypeScript` · `FastAPI` · `Fastify` · `Cloudflare` · `GitHub Actions` · `Playwright`

## Products

### [NGOsoftware](https://ngosoftware.app)

*A portal for NGOs to run their programmes, donors and finances in one place.*

Any NGO can have its own portal on NGOsoftware, with its own name, logo, users and reports.

- **Activity registers** – one register per donor; record what was done each day, with photos, PDFs or Drive links as evidence
- **Donor accounts and statements** – activities and costs are billed to the donor, payments are set against them, monthly statements in English or Turkish
- **Invoices, receipts and letters** – numbered documents with letterhead, signature and stamp, as PDF in one click
- **Programmes** – orphan sponsorship, cataract operations, water wells, Qurbani season and beneficiary lists
- **Books** – double-entry books built from the records: trial balance, income and expenditure, balance sheet, funds by donor
- **Staff, payroll and assets** – staff list and ID cards, monthly payroll, asset register with barcode labels

Built with: `Node.js` · `Fastify` · `PostgreSQL (Neon)` · `Cloudflare` · `GitHub Actions` · `Playwright` end-to-end tests

Multi-organisation from the start: every NGO gets its own portal, branding and user roles, with approvals for sensitive changes and a full activity record.

More: [ngosoftware-overview](https://github.com/jama-bey/ngosoftware-overview)

---

### RA Reconciliation

*Reconciles Medicaid remittance advice (RA) for home care agencies, every claim line to the cent.*

- **Reads the payer's RA PDFs** and checks every claim line ties out to the payment, to the cent
- **Sorts each line** – paid, denied, adjusted, taken back or suspended, with reason codes in plain words
- **Matches later payments to earlier denials** and tracks what is still open
- **Work queue** by age and amount, rebill list and timely-filing alerts
- **Dashboard and PDF reports** for the agency owner

Built with: `Python` · `FastAPI` · `PostgreSQL (row-level security)` · `React` · `TypeScript` · `Vite`

Security: MFA sign-in, encrypted member IDs, no patient names stored, append-only audit log.

More: [ra-reconciliation-overview](https://github.com/jama-bey/ra-reconciliation-overview)

## Find me

- 🌐 [ngosoftware.app](https://ngosoftware.app)
- 📧 jamaabdi188@gmail.com
- 📍 Mogadishu, Somalia
