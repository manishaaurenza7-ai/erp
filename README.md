# Aurenza Academy Private Limited — ERP Starter

A Next.js 14 application based on the uploaded Aurenza ERP Phase 1 ZIP. The existing brand, company settings, logo handling, numbering, backup/restore and document preview foundation have been retained. CRUD workspaces have been added for clients, vendors, inventory/services, quotations, proforma invoices, GST invoices, purchase orders, vendor bills, payments received/made, expenses, employees and chart of accounts. Reports, tax summary, approval status changes, CSV export and printable document output are also included.

## Run locally

- Node.js 20 LTS recommended
- `npm ci`
- `npm run dev`
- Open `http://localhost:3000`

## Deploy to Vercel

1. Push this project folder to a private Git repository.
2. Import the repository in Vercel.
3. Use the default Next.js build settings (`npm run build`).
4. Deploy only after completing the cloud-backend work below and testing with non-production data.

## Important implementation boundary

**This delivered application is a browser-local functional starter, not yet a production multi-user ERP.** Records are stored in the current browser using the existing localStorage/IndexedDB foundation. Different staff members and devices do not share records. Browser role switching is not secure authentication. Do not store real financial or personal data in this build until Supabase persistence, Auth, organization membership provisioning, server-side authorization, audit logging, backup/restore and data migration are implemented and tested.

A Supabase/PostgreSQL starter schema is provided in `supabase/schema.sql`. It is a schema starting point, not a connected backend. It requires review and secure organization-owner bootstrap before use. The app currently does not read/write Supabase, and `.env.example` is a placeholder only. Never put a Supabase service-role key in browser code or a `NEXT_PUBLIC_` variable.

## Current module actions

- Add, edit, delete and duplicate records
- Search records and export visible collection data to CSV
- Generate local document numbers for quotation, proforma, tax invoice, PO, vendor bill, receipt and payment voucher records
- Print document previews using the browser print dialog (choose Save as PDF)
- GST estimate fields and basic invoice tax display
- Dashboard and summary reports based on records in the current browser
- Existing company settings and JSON backup/restore pages retained

## Known limitations before production

- No Supabase connection, secure login, multi-user access, server-side permissions or cloud backups yet.
- GST calculation is a basic estimate. It does not fully handle all Indian GST cases, reverse charge, exports, exemptions, e-invoicing/IRN, e-way bills, credit-note rules or GST return filing. Verify every tax document with a qualified tax professional.
- The current document form captures one primary line item. Multi-line item entry, item-to-invoice integration, stock movement automation and accounting journal posting are not yet complete.
- PDF output uses the browser print dialog, not a server-generated immutable PDF archive.
- Payments and outstanding summaries are not yet automatically reconciled to documents.
- Approval status changes are local and do not constitute a secure approval workflow.
- Currency selection is a display setting; foreign exchange conversion and country-specific tax compliance are not implemented.

## Production completion checklist

1. Connect Supabase Auth and database with organization-scoped RLS.
2. Create a trusted owner/bootstrap flow and invite users with roles.
3. Migrate local records and preserve document-number uniqueness in PostgreSQL transactions.
4. Implement multi-line documents, tax rules and immutable issued-document revision controls.
5. Add double-entry journal posting, ledgers, trial balance, P&L and balance sheet.
6. Add stock movement and valuation logic, purchase/sales integration and returns.
7. Add payment allocation, receivable/payable ageing and bank reconciliation.
8. Add automated backups, audit history, file storage and operational monitoring.
9. Test GST edge cases, permissions, exports, restores and concurrent numbering before live use.
