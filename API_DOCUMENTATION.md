# API Documentation

Base `http://localhost:5004/api`; JSON. Auth header `Authorization: Bearer <token>` for protected routes. Roles: admin, staff, kitchen.

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | API/database status |
| POST | `/auth/login` | Public | Staff login and 8-hour JWT |
| GET | `/me` | Authenticated | Account identity |
| GET/POST | `/menu` | Staff/kitchen read; admin create | List/filter or create menu item |
| PATCH | `/menu/:id` | Admin | Edit menu item and availability |
| GET/POST | `/tables` | Admin/staff read; admin create | List or add a table |
| PATCH | `/tables/:id` | Admin/staff | Update table details/status |
| GET/POST | `/customers` | Admin/staff | Search or create guest |
| GET/POST | `/reservations` | Admin/staff | List or reserve a table/time |
| PATCH | `/reservations/:id` | Admin/staff | Update reservation status |
| GET/POST | `/orders` | Admin/staff/kitchen read; admin/staff create | List or create an order |
| PATCH | `/orders/:id/status` | All roles | Advance placed/preparing/ready to preparing/ready/served |
| PATCH | `/orders/:id/pay` | Admin/staff | Record method and mark served bill paid |
| GET | `/dashboard` | Admin/staff | Table/menu/booking/order/revenue counters |
| GET | `/reports/sales` | Admin | Daily paid-order summary |

Reservation: `{customer,table,startAt,endAt,partySize,status?}`. Order: `{table?,customer?,items:[{menuItem,quantity}]}`. Payment: `{paymentMethod:'cash'|'card'|'bank_transfer'}`. A paid status is an internal restaurant billing entry, not gateway confirmation. Conflicts return 409; role restrictions 403.
