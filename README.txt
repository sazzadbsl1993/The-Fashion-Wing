THE FASHION WING — FRONTEND UPDATE / DATABASE FOUNDATION
NOT production-ready. Do not publish the admin or account pages to real customers yet.

Six HTML files retain the original names. Open Homepage.html for local UI testing. Save payment settings in Admin Panel first; only explicitly enabled methods appear. COD is excluded when advance is required. Invoice download captures the preview; Print / Save PDF is a fallback. CDN access and logo.png are needed. Logo was not supplied.

schema.sql is a proposed MySQL 8 schema, not an integrated backend. Import into a new empty test database using phpMyAdmin. The existing HTML still uses LocalStorage. No server API, secure authentication, OTP delivery, payment verification, data migration or cross-device synchronization is implemented. Do not import real customer data until those are implemented. The DOB trigger protects database rows only after integration.

Production integration requirements: PHP 8.2+ PDO prepared statements, HTTPS, secure HttpOnly sessions, password_hash/password_verify, CSRF protection, server-side permission checks on each endpoint, customer-scoped reads, transactional order/stock/payment validation, upload validation and private storage, SMS provider for OTP with expiry and rate limits, audit logging, backups. Replace all legacy LocalStorage data access using authenticated endpoints; never expose registered-user lists or passwords to storefront clients. Disable demo OTP and demo admin reset. Validate payment references manually or integrate a licensed gateway. Test invoice download on desktop and mobile with real logo and multi-item orders. Test all flows before deployment.

storage-inventory.txt lists keys found in the supplied HTML for migration planning. SQL has not been executed against a MySQL server. No hosting account or domain was supplied.
