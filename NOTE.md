## What I picked

The cart delivery charges display — a boundary condition bug, a customer-facing typo, and inconsistent wording between the cart drawer and cart page.

## Why it's the highest-impact thing here

Every customer sees the cart. The delivery charges line sits right above the checkout button — the most conversion-critical real estate on the page. Three issues compound here:

1. **Boundary bug:** The shipping progress bar uses `<` to determine thresholds, but the delivery charges line uses `>`. When a cart total equals exactly the free shipping threshold ($100), the progress bar says "free shipping unlocked" while the delivery charges still say "Calculated at checkout." This directly erodes trust at the moment of purchase.
2. **Typo:** The cart page displays "Calcuated at checkout" (missing 'l') — visible to every sub-$100 cart on `/cart`.
3. **Inconsistent wording:** The cart drawer says "Free" / "Free Express" while the cart page says "Free Shipping" / "Free Express Shipping."

A single knife priced at exactly $100 (or any combination hitting the threshold) triggers both the progress bar celebration and the contradictory "calculated" message simultaneously.

## What I did

Changed `>` to `>=` in both `snippets/cart-drawer.liquid` and `snippets/cart-summary.liquid` so the delivery charges line agrees with the progress bar at threshold boundaries. Fixed the "Calcuated" typo. Standardised the drawer wording to "Free Shipping" / "Free Express Shipping" to match the cart page.

Four lines changed across two files. Same logic, same fix, applied consistently.

## What I'd do next

Rebuild the Bundle Builder page. The section, CSS, and template config already exist and are well-structured (13 series collections, 2 discount tiers). The JS imports from `@theme/component` which is Horizon's internal framework — it works on the live site but breaks in isolation. I'd rewrite `bundle-builder.js` to use vanilla Web Components with standard `querySelector` and `addEventListener`, removing the framework dependency. The Liquid markup's `ref=` and `on:click=` attributes would become `data-ref=` and standard click handlers. Scope: ~200 lines of JS, no Liquid changes needed.
