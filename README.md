# Fine China’s Closet
A responsive, static catalogue with the original logo and product photographs, category filters, search, product details and a WhatsApp enquiry list. It does not process orders or payments, and does not claim prices or stock.

## Publishing
Configure GitHub Pages in Settings → Pages: Deploy from a branch → main → /(root). The project website is expected at https://thom1505.github.io/Fine-China-closet/.

## Maintaining the catalogue
- Edit `data/catalog.js` to change product names, descriptions, categories or the shop's WhatsApp number.
- Add product photo files under `assets/`. Image paths must be relative to the repository root.
- Product prices, descriptions, inventory and specifications should be confirmed by the shop.
- Only publish images cleared for use. Some supplied images are promotional product screenshots.
- The source archive contained 27 JPEG files, 15 distinct images (14 product photographs and one logo); 12 identical files were not republished as separate products. The images were resized and encoded in WebP for performance. `data/source-inventory.json` records the source inventory and duplicate filenames.
