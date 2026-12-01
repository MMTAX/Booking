# MMTAX booking pages

Static pages for https://booking.mmtax.ca, published with GitHub Pages.

- `index.html`: the client booking page.
- `admin.html`: the staff admin (sign-in with Microsoft 365 through the MMTAX CRM).

The pages hold no secrets and no client data. They call the booking app's Supabase Edge Functions
(`booking-public`, `booking-admin`). The booking app is separate from the CRM and from Payroll Centre.
