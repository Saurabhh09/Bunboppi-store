# BunBoppi Festive — Shopify theme v1.0.0

A buildless, custom Online Store 2.0 theme for the Solvenest Indian Shopify store. Designed around the approved BunBoppi logo, Fredoka/Poppins, pink/lavender/cream, and a switchable Christmas gifting treatment. No paid theme or import app is required for this theme itself.

## Start here

1. In Shopify Admin, choose **Solvenest** (not PuffPop Kids) → Online Store → Themes → Import theme → Upload zip file. Use `BunBoppi-Shopify-Theme.zip` and keep it unpublished.
2. Open Customize on the new draft theme. Under Theme settings → Brand and featured product, select the exact imported LED Bunny Earmuffs. Supplier reference: DSIN `2A57_10682`, SKU `27187_led_bunny_plush_earmuffs_1pc`. If the product cannot be selected, check its status and Online Store channel availability. Keep the store password-protected during testing.
3. Confirm the Shopify price is ₹349, the currency/market is India INR, the correct Wukusy variants and inventory are attached, and no inaccurate compare-at price is set. The theme reads product price, variants, stock, media and descriptions directly from Shopify; it does not write or override any product data.
4. Home page → Bunny hero: optional hero image picker. Use an authorized photograph of the actual product. If left blank the theme uses the selected product's featured image. The built-in approved logo is used as a fallback until a product is selected. Home page → Features and gift story: optional authorized lifestyle photo. Default is a decorative gift illustration, not a fabricated product photograph.
5. Theme settings → Contact and social: add your real customer support address and BunBoppi Instagram URL once available. Add actual shipping, returns, privacy and terms policies in Shopify Admin. The footer links existing shop policies and includes a native Shopify contact form.
6. Theme settings → Christmas styling: on by default. Switch off after the campaign to remove the festive announcement, seasonal badges, decorative sprig, candy stripe, and Christmas-specific copy. Winter headline stays editable independently.
7. Preview on a phone and desktop. Check the selected product, alternate variants, out-of-stock behavior, product gallery, add-to-bag, cart quantity updates/removal, checkout, policies, contact and links to other active Solvenest products. Do not publish or remove store password until fulfillment and payment are verified.

## GitHub — alternative to ZIP import

Create a private GitHub repository `bunboppi-shopify`, with an empty `main` branch initialized by the first push. Extract the ZIP into a local folder and open that folder in VS Code. Put `assets`, `config`, `layout`, `locales`, `sections`, `snippets`, and `templates` directly in the repository root (not in a nested directory). The ZIP contains these root directories already.

```sh
git init -b main
git add .
git commit -m "Build BunBoppi festive Shopify theme"
git remote add origin https://github.com/YOUR_USERNAME/bunboppi-shopify.git
git push -u origin main
```

Then Shopify Admin → Online Store → Themes → Add theme → Connect from GitHub. Authorize the Shopify GitHub app if prompted, choose repository and `main`, and open the connected draft theme to configure it. This creates a separate theme from one uploaded by ZIP; use the GitHub-connected version going forward to avoid duplicate editing. Shopify can sync theme-editor changes back to the branch. Do not commit credentials or app tokens.

## Implementation

- Homepage: editable hero, live featured product, benefit cards, gifting story, FAQ.
- Product page: product-specific data and media; variant dropdown, quantity, native Shopify product form, app-block slot. Other active products remain accessible through collection and product pages; they do not inherit the bunny-specific product claims. They use this theme's shared styling until their dedicated theme is published.
- Cart: native cart form for updates, removal and Shopify checkout. No fabricated payment/COD badges. Dynamic checkout is optional and defaults off.
- Collection, search, page, 404, list-collections and password templates are provided. Customer account experience is handled through Shopify's configured account system; no custom legacy customer-account templates or blog are included.
- Responsive CSS, keyboard focus, reduced motion, no fake testimonials or scarcity. The theme uses external Google Fonts with system fallbacks. The brand logo is included as a transparent WebP. An optional custom logo and favicon can be set in the theme editor.

## Verification limits

Local static checks validate JSON, schema references, basic Liquid block balance, CSS parsing and JavaScript syntax. A static browser fixture using the theme CSS and JavaScript passed layout checks at 320, 390 and 1440 px, variant price/availability and thumbnail controls. This fixture uses sample data and does not render Shopify Liquid. Shopify's hosted Liquid runtime, Wukusy sync, payment, checkout, inventory and shipping behavior cannot be exercised without access to the actual store. The theme is a first development build intended for draft upload and testing, not a verified live deployment. Supplier images are not bundled: the selected Shopify product supplies real photos. No promises of Christmas delivery, free shipping or confirmed COD are made. The theme is not affiliated with or certified by Shopify.
