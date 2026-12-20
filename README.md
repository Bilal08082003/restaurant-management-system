# Cedar House Restaurant Management

A responsive staff console for menu, dining tables, guests, reservations, kitchen orders, bills, and revenue summaries. Demo records are fictional.

## Stack and local run

React/Vite, Express 5, Mongoose, MongoDB Atlas, JWT, bcryptjs, and Zod. Use Node.js 20+. Copy `server/.env.example` to `server/.env`; configure the private Atlas URI with database `restaurant_management`, a long JWT secret, and a demo password. From `server` run `npm.cmd install`, `npm.cmd run seed`, and `npm.cmd start`. Copy `client/.env.example` to `client/.env`, then from `client` run `npm.cmd install` and `npm.cmd run dev`. Visit `http://localhost:5177`; API port 5004.

Accounts are `manager@cedar.demo` (admin), `server@cedar.demo` (staff), and `kitchen@cedar.demo` (kitchen). All use a local randomly generated password stored only in ignored `server/.env`; seed does not overwrite existing passwords.

## Workflows

Admins manage menu and tables. Staff create guests/reservations/orders; table overlaps and party sizes over table capacity are rejected. Kitchen advances orders from placed to preparing to ready. Staff marks ready orders served, then records a selected payment method for served bills. This creates a restaurant record and does not confirm payment-provider settlement. Dashboard and admin report summarize paid orders.

Repeatable seed adds 3 staff, 6 tables, 8 menu items, 4 guests, one reservation, and one synthetic paid sample order. It never drops collections.

## Security and limits

Passwords use bcrypt; JWT expires in eight hours; role guards, Zod validation, Helmet, explicit CORS, request-size limit, rate-limited login, and safe error messages are applied. Reservation overlap checking is application-level and may race under simultaneous requests; use a database slot/lock design for high concurrency. No payment gateway, notifications, or public deployment is configured.

Run `npm.cmd test`, `npm.cmd run test:db` from server and `npm.cmd run build` from client. Evidence is in `TESTING_RESULTS.md`.
