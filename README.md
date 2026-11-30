# Card Wallet

Keep all your loyalty cards in one place. A small web app: no install, no iOS coding.

## Features
- Works with no signal: once opened, the whole app is stored on the phone, so it opens at the checkout even offline
- Quick-pick NZ shops (New World, PAK'nSAVE, Everyday Rewards, Mitre 10, Farmers and more) or any custom shop
- Scan a card with the live camera, from a photo or screenshot, or type the number
- Shows a big, scanner-friendly barcode (EAN-13, EAN-8, UPC-A, UPC-E, Code 128, Code 39, ITF, Codabar) or QR code at the checkout, and keeps the screen awake while it's showing
- Self-check: each barcode is read back by the scanner library when it's shown, with a warning if it doesn't match the card number or the number doesn't fit the barcode type (a likely typo). This catches app-side mistakes; only a real till confirms the shop accepts the card
- Optional name on card, PIN (hidden until tapped), expiry date and a photo of the front
- Search, edit, delete with undo, colour per card, most-used cards on top
- Back up your cards to a file and restore them on a new phone

## How it works
- `index.html` is the app (HTML, CSS and JS in one file); `sw.js` stores it on the phone for offline use; `manifest.json` and the icons make it installable
- Barcodes drawn with [JsBarcode](https://github.com/lindell/JsBarcode) and [qrcodejs](https://github.com/davidshimjs/qrcodejs); scanning with [ZXing](https://github.com/zxing-js/library). All three are kept in `vendor/` so nothing loads from the internet at the checkout
- Cards are saved in the browser (localStorage). When run as a Claude artifact it also syncs to your Claude account; anywhere else that part is simply skipped
- PDF417, Data Matrix, Aztec and Code 93 cards can be scanned for their number, but are shown as Code 128, which the app can draw
- UPC-E cards show correctly at the till, but the in-app scanner can't read them; type the number and pick UPC-E

## Use it on your iPhone
Open the hosted app in Safari, then Share > Add to Home Screen. Use it from the Home Screen icon: Safari can clear the data of websites you haven't visited for a week, but not of Home Screen apps. Tap **Back up cards** now and then and keep the file somewhere safe.

The live camera scanner needs the app to be served over HTTPS (GitHub Pages and Netlify both are).

## Releasing a change
Bump `CACHE` in `sw.js` (e.g. `card-wallet-v2` to `card-wallet-v3`) with every change, or phones keep the old version. Phones download the new version in the background when the app is opened with signal, and use it from the next launch.
