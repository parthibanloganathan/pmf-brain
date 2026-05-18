---
skill: new-product
purpose: Scaffold a new product exploration by copying products/_template/ to products/<slug>/.
inputs:
  - product_slug (required, kebab-case)
  - product_name (optional, display name)
  - one-line description (optional)
mutates:
  - products/<slug>/  (creates full skeleton)
reads:
  - products/_template/
---

# new-product

For when you're starting a fresh exploration — could be a side bet, a new market, or a brand-new product. Use it whenever a product slug doesn't exist yet in `products/`.

## When to invoke

- User says "I'm exploring a new market: <X>"
- User says "spin up a new product: <slug>"
- User drops a call transcript for a product that doesn't exist in `products/` yet (after confirming the slug).

## Steps

1. Confirm the `product_slug` is kebab-case (lowercase, hyphens). Reject if not. Suggest a clean version.
2. Check `products/<slug>/` doesn't already exist. If it does, ABORT and tell the user.
3. Copy `products/_template/` to `products/<slug>/` (preserve directory structure including empty subdirs).
4. Update `products/<slug>/overview.md` with the product name and one-line description if provided. Leave the rest stubbed.
5. Confirm to the user: directory created at `products/<slug>/`, point them to `overview.md` for first fill-in.

## After scaffolding

The user typically does one of two things next:
- Fills in `overview.md` and `icp.md` by hand with what they already believe.
- Drops a call transcript → `intake-call` populates state from real data.

Either flow is fine.

## Hard rules

- Don't overwrite an existing product directory. Ever.
- Don't put product-specific content in `_template/`. The template is product-agnostic by design.
- Keep the slug short and memorable — it's used in paths and in conversation.

## Failure modes

- Slug collision with an existing product → ABORT.
- Slug with spaces / uppercase / special chars → reject + suggest fix.
- Template directory missing → flag as a repo integrity issue.
