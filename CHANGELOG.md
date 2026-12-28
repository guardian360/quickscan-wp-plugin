# Changelog

All notable changes to this project will be documented in this file.

## [1.0.3] - 2026-12-28

### Security
- stop anonymous requests from deleting unrelated transients through the captcha check
- remove personal data and captcha answers from logs, and turn logging off for new installs
- limit scans, captchas and report emails per IP address
- escape API values and error messages in scan results and admin pages
- require administrator rights to test the connection and manage credentials
- derive the credential encryption key from the site salt when AUTH_KEY is empty
- remove REST routes without a working handler

## [1.0.2] - 2026-12-28

### Security
- escape raw scan results in the admin fallback display
- escape quotes in shortcode, block and widget settings

## [1.0.1] - 2024-02-24

### Bug Fixes
- integrate with correct Quickscan API endpoints for email functionality
- eliminate all early translation loading sources for WordPress 6.7+
- resolve WordPress 6.7+ early translation loading warnings
- resolve WordPress 6.7+ compatibility issues and GitHub updater errors
- remove incompatible CI/CD workflows and clean up branch references

### Features
- implement comprehensive CI/CD pipeline with GitHub auto-updates

## [1.0.0] - 2024-02-23

### Features
- Initial release of Quickscan WordPress Connector
- WordPress plugin with Zoho CRM vetted access system
- Security scanning integration
- Gutenberg block support
- Widget support
- Shortcode support