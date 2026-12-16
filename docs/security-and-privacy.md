# Security, Privacy and Responsible Use

## Authorisation and scope
The active test is limited to two email accounts controlled by the project owner. Do not add other recipients without explicit informed consent and institutional approval.

## Data minimisation
- No password, OTP, recovery code, session cookie or token collection.
- GoPhish Capture Submitted Data and Capture Passwords remain disabled.
- Landing page contains no login form.
- Do not publish full addresses, App Passwords, raw headers or identifiable mailbox screenshots.

## Network controls
- Keep the GoPhish admin dashboard bound to localhost.
- Use VirtualBox Host-Only networking for the private lab.
- Do not configure public port forwarding.
- Verify the Kali IP before each test.

## Account security
- Use a Google-generated App Password only if Google makes it available.
- Never use the normal Gmail password in GoPhish.
- Keep App Password only in the local sending profile.
- Revoke it when no longer required.

## Public repository review
- Remove secrets and personal details.
- Exclude `config.json`, GoPhish database and campaign exports.
- Redact screenshots.
- Include only evidence from the authorised exercise.
