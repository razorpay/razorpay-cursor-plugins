# Shop by Razorpay

Shop by Razorpay: shop across thousands of Indian D2C brands in one integration, across Shopify, Fynd and other commerce-platform stores. Browse, compare, add to cart, apply offers and check out with all traditional and agentic payment methods, powered by Razorpay.

- **MCP endpoint:** `https://merchants.agent.razorpay.com/mcp`
- **Sign-in:** required. Every call needs a signed-in shopper. On first connect, Cursor opens Razorpay's OAuth sign-in and consent screen (scopes `commerce:read commerce:write`); until then the server answers `401` with a `WWW-Authenticate` header pointing at its OAuth metadata.

## Tools

| Tool | Purpose |
|---|---|
| `search_products` | Search products across participating brands |
| `get_product_details` | Full details for one product |
| `add_to_cart` | Add an item to the cart |
| `remove_from_cart` | Remove an item |
| `update_cart_item` | Change quantity or variant |
| `view_cart` | Show the current cart |
| `clear_cart` | Empty the cart |
| `get_offers` | Coupons applied, available and nearly available for the order |
| `apply_offer` | Apply a coupon and return the new total |
| `remove_offer` | Remove a coupon and return the restored total |
| `get_address` | List the signed-in shopper's saved delivery addresses |
| `create_checkout` | Create a Razorpay checkout for the cart |
| `complete_checkout` | Complete payment for a checkout with the shopper's chosen payment method |
| `get_order_status` | Check the status of an order |

## Prompts

| Prompt | Purpose |
|---|---|
| `shop_for` | Search across stores for a product within a budget, check delivery to a pincode, and add the pick to a cart |
| `checkout_flow` | Review the cart for a store, confirm the total, then create one checkout |
| `order_status` | Check whether a payment for an order went through |

## Checkout flow

`search_products` → cart tools → optional `get_offers` / `apply_offer` → `create_checkout` → `complete_checkout` (or pay on the hosted Razorpay checkout page) → `get_order_status`.

## Configuration

`mcp.json` holds only the public endpoint above. There are no keys, tokens or variables to set; sign-in happens through the server's OAuth flow.
