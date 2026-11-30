# MMTAX booking pages

Static pages for https://booking.mmtax.ca, published with GitHub Pages.

- `index.html`: the client booking page.
- `admin.html`: the staff admin (locked by the booking admin password).

The pages hold no secrets and no client data. They call the booking app's Supabase Edge Functions
(`booking-public`, `booking-admin`). The booking app is separate from the CRM and from Payroll Centre.
