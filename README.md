# EPIC Music Platform — starter project

This is a runnable full-stack starter, not a hosted/deployed website. It includes a dark responsive music-library frontend and an Express + SQLite backend.

## Included
- Email registration with 6-digit email confirmation before password creation
- Email/password login, password reset code flow
- User profile picture upload
- EPIC Cards with editable seed prices/durations
- Payment-proof submission (image/PDF) and pending review
- Admin approval/rejection; approved membership grants time-limited access
- Music upload gated by active membership
- Music catalogue, likes, comments, and vote records (minimum $50)
- Admin API for reviewing card submissions

## Run locally
1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env`.
3. Set a random `JWT_SECRET` of 32+ characters.
4. Set `ADMIN_EMAIL` and a strong `ADMIN_PASSWORD`.
5. Configure SMTP credentials. Email verification and reset codes will not work until SMTP is configured.
6. Run `npm install`, then `npm start`.
7. Visit `http://localhost:3000`.

## Admin endpoints
Log in using the configured admin account, then use a REST client:
- `GET /api/admin/summary`
- `GET /api/admin/submissions`
- `POST /api/admin/submissions/:id/review` with JSON `{"decision":"approve","note":"..."}` or `{"decision":"reject","note":"..."}`

Include `Authorization: Bearer <token>`.

## Important production work before launch
- Configure SMTP using a verified sending domain/provider. The displayed support address is `customersupport1602@gmail.com`; it is not automatically an outbound SMTP account.
- Add a proper payment provider and verified webhook before accepting money. This starter deliberately treats uploaded proof as a manual review workflow and does not process payments.
- Voting currently records a vote amount but does not charge the user. Connect a payment provider and reconcile successful payments before representing a vote as paid.
- Add an admin web interface, moderation/reporting, account deletion/export, audit logs, backups, malware scanning, private proof-file access, and stronger upload validation.
- Move uploads and database to managed persistent storage for production; add HTTPS, secure secrets, monitoring, rate limits, and a privacy policy/terms.
- Review licensing and distribution rights for every music upload. Do not host tracks without permission.
- Restrict proof files to administrators. The starter stores files locally and should not be exposed publicly in production.
- Have the card prices, currencies, tax treatment, refund rules, and voting terms reviewed before launch.

## Default card prices
Weekly $100; 2 weeks $200; 1 month $300; 2 months $400; 3 months $500; 6 months $700; 1 year $1,000. Edit the `defaultCards` array in `server.js` before first startup or update the database directly.
