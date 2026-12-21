# Shipment Manager

A local, single-page warehouse receiving and reconciliation workspace for Box For Less. It compares delivered items with a purchase order and prepares a reconciliation report before updating Odoo.

## Quick start (no installation required)

You do **not** need Node.js, Python, npm, APIs, a database, or a GitHub account to run the app.

1. Open the [Shipment Manager repository](https://github.com/akwesibrain/Shipment-Manager).
2. Click **Code** → **Download ZIP**.
3. Extract the ZIP to a folder on your computer.
4. Open the extracted `Shipment-Manager-main` folder.
5. Double-click `index.html`. It will open in Microsoft Edge, Chrome, or your default browser.
6. Click **Try sample PO** to explore the features with fictional data.

Keep all the files in the same folder. If the browser blocks local storage when opening files directly, use the local server method below instead.

## Open in VS Code (recommended for development)

### 1. Get the project

Download and extract the ZIP as above, or, if Git is already installed, open PowerShell and run:

```powershell
git clone https://github.com/akwesibrain/Shipment-Manager.git
cd Shipment-Manager
```

### 2. Start the local preview

1. Open Visual Studio Code.
2. Select **File → Open Folder** and choose the Shipment Manager folder.
3. Open the Extensions panel (`Ctrl+Shift+X`) and install **Live Server** by Ritwick Dey if you do not already have it.
4. Open `index.html`, right-click the editor and select **Open with Live Server**.
5. Visit [http://127.0.0.1:5501/](http://127.0.0.1:5501/) in your browser. The project is configured to use port `5501`. If Live Server opens a different URL, use the address it displays.

No npm install or build command is necessary.

### Alternative: Python local server (optional)

If Python is already installed, open PowerShell in the project folder and run:

```powershell
python -m http.server 5501 --bind 127.0.0.1
```

Then open [http://127.0.0.1:5501/](http://127.0.0.1:5501/). Leave the terminal open while using the app, and press `Ctrl+C` when finished. If the port is already in use, stop the existing server or select an unused port and open that URL.

## How to use

1. Click **CSV template** to download the expected purchase-order format. Required columns: `barcode`, `product`, and `expected`. Optional columns: `odoo_external_id`, `units_per_carton`, `units_per_pack`. Preserve leading zeros in barcodes by formatting them as text in your spreadsheet.
2. Click **Import purchase order** to load your CSV. Add the supplier, shipment/container number, arrival date and staff name.
3. Scan with a keyboard-emulating USB barcode scanner, or type a barcode manually. Enter quantities in pieces, packs or cartons. Record the batch, expiry, condition and optional evidence.
4. Resolve unexpected barcodes and inspect line items. Add correction reasons for amended quantities.
5. Review the shipment, acknowledge exceptions and record the supervisor's name. The review is local and is **not authenticated**.
6. Download the Excel-compatible reconciliation report, use **Print / PDF** and choose **Save as PDF**, or download an Odoo CSV after review. Confirm receipt-line External IDs, units and field mapping with your Odoo administrator before importing.
7. Use **Save session** to download a JSON backup. **Restore session** can reopen that backup. Shipment History lists locally saved sessions.

## Data and safety

Sessions are saved in your current browser profile and origin. Use the same browser and opening method consistently: `file://`, `localhost`, and `127.0.0.1` may have separate browser storage. Save a session backup before clearing storage, moving computers, or changing the opening method.

The app does not send any transactions to Odoo and has no live account integration. It contains fictional sample data only. Do not upload real purchase orders, exports, photos, or backups to GitHub.

## Tests (optional)

If Node.js is installed, open PowerShell in the project folder and run:

```powershell
node --test test-shipment.js
```

Expected result: 8 tests passed. Node.js is only needed to run the tests, not to use Shipment Manager.

## Project files

- `index.html`: single-page interface
- `style.css`: responsive layout and styling
- `app.js`: browser UI, local storage, exports and event handling
- `shipment-core.js`: receiving logic, validation, reconciliation and review
- `test-shipment.js`: regression tests using fictional data
- `DESIGN.md`: design direction and constraints
