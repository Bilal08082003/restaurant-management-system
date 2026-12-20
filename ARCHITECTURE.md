# Restaurant Management Architecture

Responsive staff console backed by an Express/Mongoose API and separate MongoDB Atlas database `restaurant_management`.

## Modules

- Admin/staff authentication and role checks.
- Menu and table management; customers and reservations with table/time overlap checks.
- Orders with placed → preparing → ready → served → paid workflow, item/price snapshots, kitchen queue, and recorded payment method.
- Dashboard counters and revenue/order reports.

## Data rules

Reservation windows must end after they start; active bookings on one table cannot overlap. Orders store menu price snapshots. Payment status is recorded only when staff marks a bill paid; there is no processor integration. Seeded data is synthetic.

## Checklist

Architecture/schema; auth/roles; menu/table/customer; reservation lifecycle; order/kitchen/billing; analytics; responsive client; seed; Atlas workflow test; docs/audits; GitHub.
