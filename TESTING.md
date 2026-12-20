# Testing

Run `npm.cmd test` in server for health, auth, and protected-route checks. `npm.cmd run test:db` connects to Atlas and tests staff login, kitchen and staff permissions, guest/menu/table creation, reservation overlap rejection, order snapshots, kitchen progression, payment role restriction, served-order billing, reporting, and synthetic cleanup. Tests never drop collections. Run `npm.cmd run build` in client. Record real outputs in `TESTING_RESULTS.md`.
