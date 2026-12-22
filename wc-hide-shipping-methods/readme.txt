=== WC Hide Shipping Methods ===
Contributors: saadiqbal, wpexpertsio
Tags: free shipping, hide shipping methods, hide shipping rates, local pickup, woocommerce shipping
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 2.1.0
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Hide other WooCommerce shipping methods when Free Shipping is available. Show only Free Shipping, or keep Local Pickup and methods you choose.

== Description ==

**Your customer just qualified for Free Shipping. Why is your checkout still showing Flat Rate, Express and every other paid option next to it?**

By default, WooCommerce shows every shipping method that matches the cart and address. Free Shipping lands in the same list as your paid rates, so shoppers have to stop, compare and choose. Some pick a paid option without noticing the free one. Others wonder why they are being asked to pay at all.

**WC Hide Shipping Methods removes that friction.** The moment Free Shipping becomes available, every other shipping method disappears from the cart and checkout. Your customer sees one clear, free choice and moves on to payment.

No PHP. No `woocommerce_package_rates` snippets in functions.php. No rules to build. Activate it and it works with the shipping zones you already have.

WooCommerce's own documentation on hiding other shipping methods when Free Shipping is available links to this plugin as the no-code alternative to its PHP snippets. It is used on more than 20,000 WooCommerce stores.

= Three ways to clean up your WooCommerce checkout =

Choose the behavior that fits your store under WooCommerce > Settings > Shipping > Shipping options:

1. **Show only Free Shipping.** Hide Flat Rate, Local Pickup and every other method when Free Shipping is available. This is the default.
2. **Show Free Shipping and Local Pickup only.** Hide all paid delivery rates, but let local customers still collect their order.
3. **Keep the methods you choose.** Pick any extra methods from your shipping zones, for example an express or next-day option, to stay visible next to Free Shipping.

If Free Shipping is not available for the cart, nothing is hidden and your customers see your normal shipping options.

= Not using the Free Shipping method? Turn on zero-cost rates =

Plenty of stores give away delivery without ever touching WooCommerce's Free Shipping method. They set a Flat Rate to 0, use a table rate that drops to 0 above a threshold, or let another shipping plugin return a free rate.

Tick **Treat any shipping rate that costs 0 as Free Shipping** and the plugin reacts to those rates exactly as it does to Free Shipping: the moment one is available, the paid methods are hidden.

Local Pickup normally costs 0 as well, so it is never counted as free. It stays under your control through the two settings above. The option is off by default, so nothing about your checkout changes until you turn it on.

= Features =

* **Hide other shipping methods when Free Shipping is available** — automatically, on the cart and checkout.
* **Hide Flat Rate when Free Shipping is available** — no more paid rate competing with the free one.
* **Hide Local Pickup too, or keep it** — your choice, with one setting.
* **Keep selected shipping methods visible** — choose them from a list pulled from your WooCommerce shipping zones.
* **Treat zero-cost rates as Free Shipping** — works when your free delivery is a Flat Rate set to 0, a table rate, or a rate from another shipping plugin.
* **Works with your Free Shipping rules** — minimum order amount, free shipping coupons, or both. WooCommerce decides when Free Shipping is available; the plugin cleans up the list.
* **Block and classic checkout** — supports the WooCommerce Cart and Checkout blocks and the classic shortcode cart and checkout.
* **New Local Pickup (Blocks edition) supported** — works with WooCommerce's pickup locations as well as classic Local Pickup.
* **Shipping zones compatible** — reads the methods already set up in your zones and never edits them.
* **HPOS compatible** — declares compatibility with WooCommerce High-Performance Order Storage.
* **Free, with nothing locked** — every feature on this page is included.

= More control than the built-in WooCommerce checkbox =

Since version 9.9, WooCommerce includes a basic "Hide shipping rates when free shipping is available" checkbox. It is a good start, but it is all-or-nothing: Local Pickup always stays visible and you cannot keep any other method.

WC Hide Shipping Methods gives you the choices the checkbox does not:

* Show **only** Free Shipping, with Local Pickup hidden as well.
* Show Free Shipping **and** Local Pickup, and nothing else.
* Keep **any methods you select**, such as an express option, alongside Free Shipping.
* React to **any rate that costs 0**, not only the Free Shipping method.

When you use this plugin, leave the built-in WooCommerce checkbox unticked and let the plugin manage which shipping methods are shown.

= Who uses WC Hide Shipping Methods? =

* Stores with a **free shipping threshold** ("Free shipping on orders over $50") that want the free option to stand out once the cart qualifies.
* Stores running **free shipping coupons** that want the coupon to clearly remove shipping costs.
* Shops that offer **Free Shipping and Local Pickup** and want to show only those two.
* Stores that want to keep a **faster paid option**, like express delivery, next to Free Shipping for customers in a hurry.
* Stores whose free delivery is a **zero-cost Flat Rate** or a free rate from another shipping plugin.
* Anyone who wants a cleaner shipping step at checkout **without hiring a developer or editing PHP**.

= Need to hide shipping methods by rules? Meet Custom Hide Shipping Methods =

This free plugin does one job extremely well: it reacts to Free Shipping being available. When your store needs more, **[Custom Hide Shipping Methods for WooCommerce](https://woocommerce.com/products/custom-hide-shipping/?utm_source=wordpressorg&utm_medium=readme&utm_campaign=wc-hide-shipping-methods)** by the same team lets you hide or show any shipping method with rule-based conditions:

* **Cart:** weight, quantity, and subtotal before or after discounts. Hide express delivery for heavy orders, or set rules for weight ranges.
* **Location:** country, state, city, postcode, or shipping zone.
* **Customer:** user role, including guests and logged-in customers. Keep wholesale-only shipping for wholesale buyers.
* **Payment method:** for example, hide premium shipping when the customer chooses Cash on Delivery.
* **Products:** products, variations, categories, tags, SKUs, and shipping classes in the cart.

Combine conditions with AND/OR logic, set rule priorities, and use it on both the classic and block checkout. If no rule matches, your checkout stays exactly as it is.

Custom Hide Shipping Methods is a separate paid extension sold on WooCommerce.com. You do not need it to use this free plugin.

= For developers =

The `wc_hide_shipping_is_free_rate` filter decides whether a given rate counts as Free Shipping. It receives the current decision, the rate object and the shipping package, so you can treat a rate from any shipping plugin as free.

= Documentation and support =

* Support forum: [WordPress.org support](https://wordpress.org/support/plugin/wc-hide-shipping-methods/)
* Bug reports and feature requests: [WPExperts Support Center](https://shiponward.com/portal/objects-pakistan/WCS)

== Installation ==

1. In your WordPress admin, go to Plugins > Add Plugin.
2. Search for "WC Hide Shipping Methods".
3. Click Install Now, then Activate. WooCommerce must be active.
4. Go to WooCommerce > Settings > Shipping > Shipping options.
5. In the "Shipping Method Visibility" section, choose: show only Free Shipping, or show Free Shipping and Local Pickup.
6. Optionally, select additional methods to keep visible, then save.

Make sure at least one shipping zone has a Free Shipping method with the requirement you want, such as a minimum order amount or a coupon. If your store gives free delivery through a rate that costs 0 instead, tick "Treat any shipping rate that costs 0 as Free Shipping" in the same section.

== Frequently Asked Questions ==

= How do I hide other shipping methods when Free Shipping is available in WooCommerce? =

Install and activate WC Hide Shipping Methods. By default, as soon as Free Shipping is available for the customer's cart, all other shipping methods are hidden on the cart and checkout. No code is needed.

= How do I show only Free Shipping in WooCommerce? =

Use the default setting, "Show Free Shipping only". When the cart qualifies for Free Shipping, Flat Rate, Local Pickup and every other method are hidden.

= How do I hide Flat Rate when Free Shipping is available? =

Activate the plugin. Flat Rate, like every other paid method, is hidden whenever Free Shipping is available. When the cart does not qualify for Free Shipping, Flat Rate shows as usual.

= My free delivery is a Flat Rate set to 0, not the Free Shipping method. Will the plugin work? =

Yes. Go to WooCommerce > Settings > Shipping > Shipping options and tick "Treat any shipping rate that costs 0 as Free Shipping". The plugin then hides the other methods whenever a rate costing 0 is available, including free rates returned by other shipping plugins.

= Will a free Local Pickup hide my paid shipping methods? =

No. Local Pickup usually costs 0, so it is never treated as Free Shipping. Whether it stays visible is decided by the two main settings, not by its price.

= Can I show only Local Pickup and Free Shipping? =

Yes. Choose "Show Free Shipping and Local Pickup only" in WooCommerce > Settings > Shipping > Shipping options. All other methods stay hidden while Free Shipping is available.

= Can I keep express shipping or another method visible next to Free Shipping? =

Yes. Use the "Additional methods to display" setting and select any methods from your shipping zones. They stay visible alongside Free Shipping.

= Can I hide shipping methods without code or a functions.php snippet? =

Yes. That is exactly what this plugin is for. It replaces the `woocommerce_package_rates` snippets commonly used for this job, and it keeps working when you update your theme.

= What is the difference between this plugin and WooCommerce's "Hide shipping rates when free shipping is available" setting? =

The built-in setting always keeps Local Pickup visible and offers no choices. This plugin lets you hide Local Pickup too, keep it on purpose, keep any other methods you select, and react to any rate that costs 0. Leave the built-in checkbox unticked when you use this plugin.

= Does it work with a free shipping minimum order amount or a free shipping coupon? =

Yes. WooCommerce decides when Free Shipping is available, based on the requirements you set on the Free Shipping method (minimum order amount, coupon, or both). Once Free Shipping is available, the plugin hides the other methods.

= Does it hide shipping methods on the cart page too? =

Yes. The same shipping options are shown on the cart and the checkout, so the other methods are hidden on both.

= Does it work with the WooCommerce Cart and Checkout blocks? =

Yes. It works with the Cart and Checkout blocks and with the classic shortcode cart and checkout.

= Is it compatible with the new Local Pickup (Blocks edition)? =

Yes. It recognizes both the new pickup locations method and classic Local Pickup.

= Is it compatible with WooCommerce shipping zones? =

Yes. The plugin reads the methods you have already set up in your shipping zones. It never creates, edits or deletes shipping methods.

= Is it compatible with High-Performance Order Storage (HPOS)? =

Yes, the plugin declares HPOS compatibility.

= Can I hide shipping methods by country, cart weight, user role or payment method? =

Not with this free plugin; it only reacts to Free Shipping being available. For rule-based hiding by location, weight, quantity, subtotal, user role, products or payment method, see [Custom Hide Shipping Methods for WooCommerce](https://woocommerce.com/products/custom-hide-shipping/?utm_source=wordpressorg&utm_medium=readme&utm_campaign=wc-hide-shipping-methods), a paid extension by the same team.

= Where are the plugin settings? =

WooCommerce > Settings > Shipping > Shipping options, in the "Shipping Method Visibility" section.

= I need help or want to suggest a feature. Where do I go? =

Post in the [support forum](https://wordpress.org/support/plugin/wc-hide-shipping-methods/) or use the [WPExperts Support Center](https://shiponward.com/portal/objects-pakistan/WCS).

== Screenshots ==

1. Free Shipping is available, so every other shipping method is hidden at checkout.
2. Without the plugin, WooCommerce shows Free Shipping next to every paid shipping method.
3. Show Free Shipping and Local Pickup only, and hide all paid rates.
4. One setting under WooCommerce > Settings > Shipping > Shipping options.
5. Keep extra methods, such as express delivery, visible next to Free Shipping.

== Changelog ==

= 2.1.0 =
* New: "Treat any shipping rate that costs 0 as Free Shipping" setting, for stores whose free delivery is a zero-cost Flat Rate, a table rate, or a rate from another shipping plugin. Off by default. Local Pickup is never treated as Free Shipping.
* New: `wc_hide_shipping_is_free_rate` filter for developers.
* Fix: with "Show Free Shipping only", a method chosen under "Additional methods to display" no longer hides the other methods when Free Shipping is not available.
* Fix: reactivating the plugin no longer resets the saved Free Shipping option.
* Fix: a stray ellipsis in the plugin name shown on the Plugins screen.
* Tweak: removed an unused settings field function and refreshed the translation template.

= 2.0.8 =
* Tested with WordPress 7.2 and WooCommerce 11.4.
* Updated plugin description, FAQ and screenshots.

= 2.0.7 =
* Compatibility tested with WordPress 7.1 and WooCommerce 11.x.

= 2.0.6 =
* Compatibility tested with WordPress 7.0.

= 2.0.5 =
* Compatibility tested with WordPress 6.8 and WooCommerce 10.0.

= 2.0.4 =
* Minor fixes and maintenance.

= 1.8.4 =
* New: "Additional methods to display" setting to keep selected shipping methods visible alongside Free Shipping.

= 1.8.3 =
* Fix: pickup location method IDs are now detected correctly.

= 1.7 =
* New: support for High-Performance Order Storage (HPOS) and the Cart and Checkout blocks.

= 1.0 =
* Initial release.

== Upgrade Notice ==

= 2.1.0 =
Adds an optional setting to treat zero-cost shipping rates as Free Shipping, plus three fixes. Your checkout behaves exactly as before until you turn the new setting on.
