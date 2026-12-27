# Open findings

Manifest: `package-lock.json`

Findings open as of the latest scan. This page is updated automatically whenever they change.

## Malware and tampering

No open findings.

## Other findings

| Packages | Category | Finding | Status | CVSS | Details |
|---|---|---|---|---|---|
| `pkg:npm/minimist@1.2.0` | vulnerabilities | CVE-2021-44906 | ❌ fail | 9.8 | Minimist is vulnerable to Prototype Pollution via the setKey function. |
| `pkg:npm/lodash@4.17.11` | vulnerabilities | CVE-2019-10744 | ❌ fail | 9.1 | Lodash is vulnerable to Prototype Pollution via the defaultsDeep function. |
| `pkg:npm/lodash@4.17.11` | vulnerabilities | CVE-2026-4800 | ❌ fail | 8.1 | Lodash is vulnerable to code injection via _.template imports key names, allowing an attacker to inject arbitrary code at template compilation time. |
| `pkg:npm/moment@2.29.1` | vulnerabilities | CVE-2022-24785 | ❌ fail | 7.5 | Moment.js is vulnerable to a path traversal vulnerability when a user-provided locale string is directly used to switch moment locale. |
| `pkg:npm/moment@2.29.1` | vulnerabilities | CVE-2022-31129 | ❌ fail | 7.5 | Moment.js is vulnerable to a Regular Expression Denial of Service (ReDoS) attack due to inefficient parsing algorithm. |
| `pkg:npm/lodash@4.17.11` | vulnerabilities | CVE-2020-8203 | ❌ fail | 7.4 | Lodash is vulnerable to prototype pollution when using _.zipObjectDeep. |
| `pkg:npm/lodash@4.17.11` | vulnerabilities | CVE-2021-23337 | ❌ fail | 7.2 | Lodash is vulnerable to Command Injection via the template function. |
| `pkg:npm/lodash@4.17.11` | vulnerabilities | CVE-2025-13465 | ❌ fail | 6.9 | Lodash is vulnerable to prototype pollution via the _.unset and _.omit functions. |
| `pkg:npm/minimist@1.2.0` | vulnerabilities | CVE-2020-7598 | ❌ fail | 5.6 | minimist is vulnerable to prototype pollution via a 'constructor' or '__proto__' payload. |
| `pkg:npm/lodash@4.17.11` | vulnerabilities | CVE-2020-28500 | ❌ fail | 5.3 | Lodash is vulnerable to Regular Expression Denial of Service (ReDoS) via the toNumber, trim and trimEnd functions. |
| `pkg:npm/node-fetch@2.6.0` | vulnerabilities | CVE-2022-0235 | ⚠️ warn | 6.1 | node-fetch exposes sensitive information to an unauthorized actor by forwarding secure headers to untrusted sites. |
| `pkg:npm/node-fetch@2.6.0` | vulnerabilities | CVE-2020-15168 | ⚠️ warn | 5.3 | node-fetch does not honor the size option after following a redirect, potentially leading to denial of service or resource exhaustion. |
