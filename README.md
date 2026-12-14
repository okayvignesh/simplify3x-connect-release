# simplify3x-connect release

Source package of **Simplify3x Connect 0.31.33**, the MCP server that drives SimplifyQA from any AI client over stdio or HTTP.

| File | |
|---|---|
| `simplify3x-connect-0.31.33.zip` | Full source (no `node_modules`, no `dist`) |
| `SHA256SUMS` | Checksum of the zip |

## What's in 0.31.33

- Security fixes: command-injection-safe setup terminal, caller file paths only on a local server, sanitised log file names, CSPRNG confirm tokens, constant-time gateway token check, Host-header validation on loopback, `X-Powered-By` off, prototype-pollution guards, CSP / HSTS / nosniff / no-framing headers, SHA-256 instead of SHA-1, bounded spreadsheet columns, scanner-safe test fixtures.
- Dependencies updated (incl. overrides for `fflate` 0.8.4 and `express-rate-limit` 8.7.x): `npm audit --omit=dev` reports 0 vulnerabilities.
- Secret-endpoint mode: `QA_MCP_SECRET_ENDPOINT` with `x-apm-id` / `x-secret-name` headers (see the README inside the zip).

## Build and run

```bash
unzip simplify3x-connect-0.31.33.zip
cd simplify3x-connect
npm ci
npm run build
npm run start:http   # HTTP gateway; or: npm start  (stdio)
```

Requires Node.js 20 or later. A `Dockerfile` and `.env.example` are included; configuration is described in the README inside the zip.

License: MIT
