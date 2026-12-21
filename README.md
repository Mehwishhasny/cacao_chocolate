# CACAO — Complete Storefront

A multi-page, responsive static chocolate store concept. Start with index.html using VS Code Live Server. Deploy the contents of this folder to Vercel or any static web host. No build command, package install or API key is needed.

## Pages
- index.html: compact animated Motion Edition homepage, product rail, seasonal promotion, snap interaction, crafting story, gift builder, mood finder.
- collection.html: 9 product concepts, live search, category filters, sorting, quick view.
- festive.html: Christmas, New Year, Eid, Diwali and Valentine's Day occasion filters.
- gifting.html: 6- and 12-piece custom gift boxes, message and autofill.
- product.html?id=dark (or hazelnut, pistachio, discovery, christmas, newyear, eid, diwali, valentine): shared product details template.
- experience.html: chocolate snap and mood finder.
- about.html: brand story and chocolate-making steps.
- contact.html: local enquiry preview and FAQs.
- checkout.html: bag summary and simulated order preview.

## Files
style.css / main.js: original Motion Edition styling and interactive features, adapted for multiple pages.
store.css / store.js: shared storefront components, modal, filters, local shopping bag, mobile nav and animations.
catalog.js: editable product names, prices, categories, concept recipes and image references.
assets/: six original AI-generated photorealistic chocolate images and favicon, all bundled locally. Festive product art uses existing flavour and gift-box imagery as inspiration rather than new photos of actual seasonal packages.

The cart is stored in the browser's localStorage (same origin). The contact form and checkout are demonstrations only; nothing is sent and no payment, order, inventory or delivery backend is connected. Product and allergen descriptions and AED prices are fictional sample data, not certified food labels.

Testing: all nine pages rendered in isolated Chromium with bundled images embedded; product filters, quick-view quantity, gift builder, checkout arithmetic, contact preview, and mobile menu handlers tested. Storage continuity was simulated using the same saved cart data across isolated pages. Live browser navigation was restricted by the environment. Serve locally to test full cross-page navigation and persistence.

## Sweet Surprise update
- Removed asterisks across all pages and replaced the logo mark with a small full stop.
- Replaced the scrolling ticker with a rotating announcement carousel, navigation and pause controls.
- Home welcome offer appears once per browser-tab session (after 3 seconds); reopen from the announcement or footer on any page.
- SWEET20 applies a 20% discount to the cart subtotal, persists across pages, can be entered or removed at checkout, and is reflected in the order preview. This is a frontend demonstration: real first-order eligibility, single-use restrictions, and payments require a backend.

## Refined edition
Removed decorative section and product sequence numbers. Unified backgrounds across all nine pages to cobalt, navy, warm ivory and limited yellow highlights. Actual prices, quantities, percentages, years and cart counts are unchanged. The original promotional modal and SWEET20 discount are retained.

## Final Pop palette
Cobalt blue, lemon yellow and white, with neutral ink and subtle off-white surfaces. Yellow returns to the hero ticket, announcement carousel, festive banner and purchase accents. Layout, nine pages, discount code and interactions remain unchanged.

## Snap animation correction
The homepage and Experience page now animate two independently clipped photographic chocolate pieces. Both remain visible after splitting, with a central photo of the selected filling. Replay automatically resets and breaks the chocolate again. The motion is a photographic effect, not a physical fracture simulation.

## Reveal repair
The homepage and Experience page now use a native details/summary disclosure. The selected filling photo is deliberately placed above the split pieces, with a larger uninterrupted view. Replay and flavour switching are handled in reveal.js independently of main.js. Use a fresh extracted folder or replace all files (including reveal.css and reveal.js).
