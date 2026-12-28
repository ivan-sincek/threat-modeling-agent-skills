# DREAD Threat Model

## Metadata

| <!-- Key --> | <!-- Value --> |
| --- | --- |
| **Project Name** | OWASP Juice Shop |
| **Created At** | 2026-05-31 |
| **Created By** | Claude Opus 4.6 |
| **Created With** | DREAD Threat Modeling Framework 5.0 |

## Threat Details

### STRIDE-1: JWT Signature Verification Bypass in Authorization Middleware

| <!-- Key --> | <!-- Value --> |
| --- | --- |
| **ID** | STRIDE-1 |
| **Name** | JWT Signature Verification Bypass in Authorization Middleware |
| **Severity** | Critical |
| **Total Score** | 46 |
| **Damage** | 10 - Impersonation of arbitrary users, including administrators, with full read/write access to privileged endpoints. |
| **Reproducibility** | 10 - `express-jwt@0.1.3` accepts JWTs using the `none` algorithm, allowing unsigned JWTs to consistently bypass signature verification. |
| **Exploitability** | 8 - An attacker only needs to change the JWT algorithm to `none` and remove the signature. |
| **Affected Users** | 10 - All users, including administrators, can be affected. |
| **Discoverability** | 8 - The vulnerable dependency version is exposed in the public `package.json`, and CVE-2020-15084 is widely detected by SCA tooling. |
| **CVE** | CVE-2020-15084 |
| **Exploit Code Maturity** | Attacked |
| **Exploit Resources** | https://github.com/auth0/express-jwt/security/advisories/GHSA-6g6m-m6h5-w9gf<br>https://nvd.nist.gov/vuln/detail/CVE-2020-15084<br>https://portswigger.net/web-security/jwt |

### STRIDE-2: Insecure Direct Object Reference in `/rest/basket/:id`

| <!-- Key --> | <!-- Value --> |
| --- | --- |
| **ID** | STRIDE-2 |
| **Name** | Insecure Direct Object Reference in `/rest/basket/:id` |
| **Severity** | High |
| **Total Score** | 34 |
| **Damage** | 4 - Disclosure of other customers' basket contents, quantities, and applied coupons. |
| **Reproducibility** | 10 - The endpoint does not verify basket ownership, allowing unauthorized requests to consistently succeed. |
| **Exploitability** | 8 - An authenticated attacker only needs another customer's basket ID. |
| **Affected Users** | 6 - Any customer with an active basket can be affected. |
| **Discoverability** | 6 - Predictable basket IDs allow straightforward sequential enumeration. |
| **CVE** | N/A |
| **Exploit Code Maturity** | Proof-of-Concept |
| **Exploit Resources** | https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/<br>https://portswigger.net/web-security/access-control/idor |

## Threat Summary

| ID | Severity | Total Score | Name |
| --- | --- | --- | --- |
| STRIDE-1 | Critical | 46 | JWT Signature Verification Bypass in Authorization Middleware |
| STRIDE-2 | High | 34 | Insecure Direct Object Reference in `/rest/basket/:id` |
