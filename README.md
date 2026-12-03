# MMTAX booking pages

Static pages for https://booking.mmtax.ca, published with GitHub Pages.

- `index.html`: the client booking page.
- `annualreturnpay.html`: the Annual Return payment page (owner FM, 2026-12-03; `pay.html` only forwards to it): company name, email, phone, a fixed $42.67 fee,
  card payment on Stripe's secure page; after paying, a receipt, an office email and the payment on the CRM client page.
- `admin.html`: the staff admin (sign-in with Microsoft 365 through the MMTAX CRM).

The pages hold no secrets and no client data. They call the booking app's Supabase Edge Functions
(`booking-public`, `booking-admin`). The booking app is separate from the CRM and from Payroll Centre.

## Outlook button (owner FM, 2026-12-02)
`outlook/` holds the "MMTAX Booking" Outlook add-in: `panel.html` (add a one-time link to an email, see a person's
appointments), `signin.html` (Microsoft sign-in through the CRM), icons, and `manifest.xml`, which an admin uploads in
Microsoft 365 admin center > Settings > Integrated apps > Upload custom apps.
