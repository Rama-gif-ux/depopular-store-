# DEPOPULAR Store

A responsive e-commerce starter for DEPOPULAR with:
- Responsive storefront, category filtering, search and sorting
- Cart and checkout
- Server-side order storage in `data.json`
- Admin sign-in, product creation and order status updates
- TZS display and Tanzania-oriented checkout fields

## Run
1. Install Node.js 18 or newer.
2. In this folder run: `npm start`
3. Open `http://localhost:3000`

Set a strong admin password before running:
- macOS/Linux: `ADMIN_PASSWORD='your-strong-password' npm start`
- PowerShell: `$env:ADMIN_PASSWORD='your-strong-password'; npm start`

The default password is only for local testing and must be changed.

## Important before public launch
This is a functional starter, not a fully audited production commerce platform.
- Replace JSON-file storage with a managed database for concurrent/high-volume use.
- Add HTTPS, rate limiting, secure deployment secrets, backups, monitoring and security review.
- Configure a real domain, business contact details, delivery policy, returns policy and privacy policy.
- Mobile-money options are currently checkout preferences only. Actual M-Pesa, Airtel Money or Mixx by Yas/Tigo Pesa payments require a merchant account, provider API credentials, callback/webhook configuration and testing. No payment is collected by this starter.
- Customer accounts and password-based customer login are not implemented; admin authentication is server-side.
- Product photos can be added by extending product image upload/storage; current catalogue uses emoji illustrations.

Never publish with the default admin password.


## Store contact details
The storefront footer displays these contact channels supplied by the store owner:
- nurathabdulabdul@gmail.com
- ramadhanikhalifa0568@gmail.com
- 0785 209 186
- 0635 030 268
