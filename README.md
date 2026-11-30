# Card Wallet

Keep all your loyalty cards in one place. A single-file web app: no install, no iOS coding.

## Features
- Quick-pick NZ shops (New World, PAK'nSAVE, Everyday Rewards, Mitre 10, Farmers and more) or any custom shop
- Scan a card by taking a photo of its barcode, or type the number
- Shows a big, scanner-friendly barcode (EAN-13, Code 128, Code 39) or QR code at the checkout
- Search, edit, delete with undo, colour per card, most-used cards on top

## How it works
- `index.html` is the whole app (HTML, CSS and JS in one file)
- Barcodes drawn with [JsBarcode](https://github.com/lindell/JsBarcode) and [qrcodejs](https://github.com/davidshimjs/qrcodejs); photo scanning with [ZXing](https://github.com/zxing-js/library)
- Cards are saved in the browser (localStorage). When run as a Claude artifact it also syncs to your Claude account; anywhere else that part is simply skipped

## Use it on your iPhone
Host `index.html` anywhere (e.g. GitHub Pages or Netlify), open it in Safari, then Share > Add to Home Screen.
