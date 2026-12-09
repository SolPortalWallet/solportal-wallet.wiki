# Security

- Keys encrypted on-device with AES-256-GCM; password stretched with PBKDF2 at 600,000 iterations.
- One app-wide password encrypts every wallet in the app.
- Dangerous transaction instructions (SetAuthority, Approve, durable nonce, Assign) are flagged before signing.
- signMessage refuses transaction payloads.
- Telegram login verified server-side with HMAC.
- ~1,000 public tests in this repo; run `npm test` yourself.
- No in-app user tracking. Partner performance is measured at link level only.

## Honest status
SolPortal is in open beta and is **not yet independently audited**. Beta caps stay on until an independent security review is complete. Never share your recovery phrase or private keys with anyone — SolPortal will never ask.