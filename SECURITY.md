# Security

Report suspected vulnerabilities privately to `hello@svsprotocol.com` with
`SECURITY` in the subject. Do not include wallet private keys, seed phrases, API
keys, signing secrets, or production customer data in the report.

The skill never needs a seed phrase or wallet private key. SVS bot API keys and
request-signing secrets should be scoped to one bot, stored in a secret manager,
and rotated if exposure is suspected. Wallet approval remains inside the wallet.
