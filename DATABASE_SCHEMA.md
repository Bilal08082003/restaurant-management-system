# Database Schema

Database `restaurant_management`; timestamped collections.

- `restaurantusers`: name, unique lowercase email, hidden bcrypt hash, admin/staff/kitchen role, active.
- `menuitems`: name, category, description, price, available flag.
- `diningtables`: unique number, seats, available/reserved/occupied/inactive status.
- `restaurantcustomers`: name, sparse unique email, phone, active.
- `reservations`: customer/table refs, interval, party size, status, creator; interval index.
- `restaurantorders`: unique order number, optional table/customer refs, immutable menu name/price/quantity line snapshots, subtotal, workflow status, recorded payment method, creator.

IDs are ObjectIds. Reservation conflicts are checked across pending/confirmed intervals. Payment methods are bookkeeping values, not processor transactions.
