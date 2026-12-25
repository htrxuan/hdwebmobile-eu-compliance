=== EU Omnibus Lowest Price & GPSR for WooCommerce – HDWebmobile ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: omnibus, gpsr, price history, product safety, eu
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.6
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Show the lowest 30-day price on sale items, product safety (GPSR) details and a legal guarantee notice on your WooCommerce product pages.

== Description ==

Stores that sell to customers in the European Union need to show some extra information on product pages. HDWebmobile EU Compliance helps your WooCommerce store display three of the most common items:

**1. Lowest prior price (Omnibus Directive).** When a product is on sale, shoppers must be able to see the lowest price it had in the 30 days before the discount. The plugin records every price change automatically and shows a line such as "Lowest price in the 30 days before this discount: 99.00" under the price.

**2. Product safety details (GPSR).** Show the manufacturer, the responsible person in the EU and safety information in a "Product safety" tab. Set store-wide defaults once and override them on any product.

**3. Legal guarantee notice.** Show your legal guarantee text under the add-to-cart button and in the safety tab, with an option to hide it on individual products.

This plugin displays the information you enter. It is not legal advice: check which rules apply to your store and country.

= Features =
* Automatic price history for simple products and every variation
* Records manual edits, bulk edits and WooCommerce's scheduled sales
* Lowest-prior-price line on product pages, optionally in shop and category lists too
* Adjustable period (30 days by default) and wording
* Variation-aware: the notice updates when a shopper picks a variation
* "Product safety" tab with manufacturer, EU responsible person and safety information
* Store-wide defaults with per-product overrides in the product data panel
* Legal guarantee notice with a per-product "hide" option
* Works with block themes and classic themes
* Old price history is cleaned up automatically

= Technical & Security Highlights =
* Only users who can manage WooCommerce can change settings, protected by a nonce; product fields are saved inside WooCommerce's own nonce-checked product save.
* All texts are stored as plain text and escaped when shown, so nothing entered can add scripts or markup to your pages.
* The price history table is only written by the plugin itself, with prepared database queries.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Price history starts when the plugin is activated. Until a product has older history, its regular price is shown as the earlier price.
* Prices changed directly in the database (bypassing WooCommerce) are not recorded.
* Variable products show the notice for the selected variation, not for the price range.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-eu-compliance` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > EU Compliance** to review the settings.

== How to Use ==

= 1. Lowest prior price =
It works straight away. Put a product on sale and the notice appears under its price. Adjust the period and the wording on the settings screen.

= 2. Product safety =
Enter your default manufacturer, EU responsible person and safety information on the settings screen. To use different details for one product, fill in the "EU compliance" fields in that product's General tab.

= 3. Legal guarantee =
Tick "Show notice" under Legal guarantee and adjust the text.

== Frequently Asked Questions ==

= Which price is shown as the lowest earlier price? =
The lowest price the product had during the chosen period (30 days by default) before its current sale price started. If the sale has a start date, that date is used.

= Does it work with variable products? =
Yes. Every variation has its own history, and the notice appears when the shopper selects a variation.

= What happens to the data if I delete the plugin? =
Deleting the plugin removes its settings, the price history table and the per-product EU fields.

== Screenshots ==

1. The lowest prior price under a discounted product's price.
2. The Product safety tab.
3. The settings screen.

== Changelog ==

= 1.0.6 =
* Fixed: a variable product whose variations share one price now shows the lowest prior price before a variation is chosen.

= 1.0.5 =
* The plugin's settings screen now links to a paid setup service, and can ask once for a WordPress.org review after the plugin has been used successfully. The request can be dismissed for good.

= 1.0.4 =
* Clearer plugin name and short description. No functional changes.

= 1.0.3 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.2 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.1 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.0 =
* Initial release: lowest prior price notice with automatic price history, product safety (GPSR) tab and legal guarantee notice.

== Upgrade Notice ==

= 1.0.6 =
Fixed: a variable product whose variations share one price now shows the lowest prior price before a variation is chosen.
