# Xinzuo Cart Fix — TYICDI Submission

Fix for the cart delivery charges display: boundary condition bug, customer-facing typo, and inconsistent wording between cart drawer and cart page.

## Loom

[Video Intro](https://www.loom.com/share/01b6480c031441bc8b3820d14da4d31b)



## What changed

- `snippets/cart-drawer.liquid` — `>` to `>=` on shipping thresholds, standardised wording to "Free Shipping" / "Free Express Shipping"
- `snippets/cart-summary.liquid` — `>` to `>=` on shipping thresholds, fixed "Calcuated" typo

See [NOTE.md](NOTE.md) for the full writeup.
