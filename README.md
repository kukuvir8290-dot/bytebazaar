# ByteBazaar

Responsive storefront preview for an India-focused electronics and maker-supplies store.

## Preview
The storefront is in `index.html`. Open it locally, or enable GitHub Pages from **Settings → Pages → Deploy from a branch → main → /(root)** for a public static preview.

## Current status
- Responsive catalog with search and category filters.
- Sample products and a browser-only demo cart.
- No real customer login, checkout, inventory reservation, order management or payment processing.
- Product prices and details are placeholders. Verify specifications, supplier costs, taxes and shipping before offering products for sale.

## Backend foundation
A Supabase project was provisioned separately in the Mumbai region. Its database foundation includes profiles, products, orders, order_items, payments and payment_webhook_events with row-level security enabled.

Before accepting orders, implement and test:
1. Server-side order creation tied to an authenticated customer.
2. Server-side price and stock validation plus safe inventory reservation.
3. Razorpay order creation on the server and payment-signature verification.
4. Verified, idempotent Razorpay webhooks and payment/order state transitions.
5. Admin authorization through trusted server-managed JWT app metadata, never client-editable profile fields.
6. Customer order history and an admin dashboard for shipping status and tracking updates.
7. Shipping, refund, privacy, tax and customer-support policies.

## Secrets and safety
Never commit API secrets, service-role keys, passwords, OTPs or private customer data. Store backend secrets only in the hosting provider's encrypted secret manager. The browser must use only a publishable key with RLS.

**Important:** GitHub Pages hosts only the static preview. It does not enable checkout, customer accounts or Razorpay.

## Contact
spyzone1432@gmail.com
