# Shipment Manager

A local, single-page warehouse receiving and reconciliation workspace for Box For Less.

## Run locally

Open index.html or serve the project using VS Code Live Server (port 5501). No external packages or API keys are required. Run the automated regression tests with node --test test-shipment.js.

## Workflow

1. Import a purchase order CSV using the included template, or try the clearly marked sample shipment.
2. Scan or type barcodes, count pieces, packs or cartons, and capture batch, expiry, item condition and optional evidence.
3. Resolve unexpected barcodes, reconcile discrepancies and record corrections.
4. Review shipments locally, keep backups, and export Excel-compatible reports, print/save PDFs, or export the accepted quantities CSV for Odoo.

The browser stores sessions locally; keep backups. The local review is not authenticated. No real Odoo transactions, accounts or direct API integration are implemented. Confirm Odoo receipt-line External IDs, units and import mapping before applying any CSV to a real system. The application contains fictional sample data only.
