# Security Policy & Project Status

## Current status

This is a personal development prototype and has **not** received an independent security audit. It should not be treated as a certified secure messenger or used as the sole protection for sensitive communications.

## Security design areas

The project explores:
- End-to-end message protection using established cryptographic libraries.
- Device identity and pair authorization.
- Session-scoped message handling.
- Android background locking and screenshot-protection APIs.
- Encrypted signalling for peer-to-peer voice.

These are design goals and implementation areas, not guarantees. A successful unit test run does not prove that the full Android application, relay deployment, device lifecycle, or end-to-end protocol is secure.

## Important limitations

- Managed runtimes may copy or retain data in memory; reliable physical zeroization cannot be guaranteed.
- Android lifecycle and screenshot behavior vary by OS version and device manufacturer.
- Network metadata may remain visible to relays or infrastructure even when message content is encrypted.
- Voice connectivity and media routing require real-device testing across different network conditions.
- The project has not been independently audited.

## Reporting a vulnerability

Do not publish active credentials, private keys, pairing tokens, message contents, or recovery data in a public issue. Use GitHub's private vulnerability reporting option where available, or contact the maintainer privately.

## Secret handling

- Never commit bot tokens, relay credentials, API keys, signing keys, or recovery secrets.
- Use runtime environment variables or a platform secret manager.
- Revoke and rotate any credential that has appeared in a public commit, even after the latest file is cleaned up.
- Removing a secret from the latest revision does not remove it from Git history.
