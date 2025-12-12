# Changelog

All notable changes to Smart Chrism Shop will be documented in this file.

## [Unreleased]

### Added
- Equity STK Push payment integration via Finserve Africa API
- Automatic payment processing (replaces manual payment instructions)
- Admin login improvements with password visibility toggle
- Enhanced error handling and logging for payment processing
- Updated payment API endpoint to Finserve Africa v3.0

### Changed
- Payment method changed from manual M-Pesa Paybill to Equity STK Push
- Updated payment flow to automatically trigger STK push on checkout
- Improved admin login UI with password toggle functionality
- Enhanced security with consistent error messages
- Updated payment API endpoint: `https://api.finserve.africa/v3-apis/payment-api/v3.0/stkussdpush/initiate`

### Security
- Improved error messages to prevent user enumeration
- Added error logging for failed login attempts
- Enhanced password security in admin login

### Fixed
- Payment processing flow improvements
- Better error handling in payment API calls

## [1.0.0] - Initial Release

### Features
- Product catalog with image management
- Shopping cart functionality
- Admin dashboard
- Order management
- M-Pesa payment integration
- Contact form with WhatsApp integration
- Responsive design
- Secure authentication

---

**Note:** This project follows [Semantic Versioning](https://semver.org/)

