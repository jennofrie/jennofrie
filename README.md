# Jennofrie Daguil (Profex0r)

Offensive security practitioner and independent vulnerability researcher based in Australia.
**28 published CVEs** through the VulnCheck CNA, across authentication libraries, ICS/SCADA software, scientific and ML model loaders, and web/API platforms.

[profexer.cloud](https://profexer.cloud) · [All CVEs](https://profexer.cloud/cves) · [Credentials](https://profexer.cloud/credentials) · [Disclosure policy](https://profexer.cloud/disclosure) · [LinkedIn](https://www.linkedin.com/in/jennofrie-daguil-194198398)

---

## Highlights

- **28 published CVEs** (VulnCheck CNA, December 2026). Credited as finder on 25 and reporter on 3.
- **5 Critical, 19 High, 4 Medium** by CVSS v4.0, so 85.7% are High or Critical. Highest scores: 9.3 (v4.0) and 9.8 (v3.1), on CVE-2026-160551 and CVE-2026-160555.
- **3 Critical advisories in Convex Auth** (`@convex-dev/auth`), all fixed upstream by the maintainer in 0.0.98 to 0.0.100.
- **4 CVEs in ICS/SCADA software:** ScadaBR, PyScada and OSHMI (substation HMI).
- **5 code-execution CVEs (CWE-502) in scientific and ML software:** ModelScope, SpeechBrain, CellProfiler, OCELOT and kafe2. The pattern behind them: [Model files are code](https://profexer.cloud/research/model-files-are-code/).

---

## Published CVEs

Sorted by CVSS v4.0 score. Scores, CWEs and credits come from the official CVE records. Each record links to the CNA advisory.

| CVE | Product | Finding | CWE | CVSS v4.0 | CVSS v3.1 | Fix status | Write-up · repo | Record |
|---|---|---|---|---|---|---|---|---|
| CVE-2026-159417 ¹ | Convex Auth | Cross-channel OTP account takeover | CWE-287 | **9.3** Critical | 9.1 Critical | Fixed in 0.0.99 | [write-up](https://profexer.cloud/blog/cve-2026-159417/) · [repo](https://github.com/jennofrie/CVE-2026-159417) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-159417) · [VulnCheck](https://www.vulncheck.com/advisories/convex-auth-before-0.0.99-account-takeover-via-phone-sign-in-provider) |
| CVE-2026-160551 | SadFile | islogin() execution-after-redirect auth bypass | CWE-698 | **9.3** Critical | 9.8 Critical | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160551/) · [repo](https://github.com/jennofrie/CVE-2026-160551) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160551) · [VulnCheck](https://www.vulncheck.com/advisories/sadfile-through-2.0-authentication-bypass-via-islogin-execution-after-redirect) |
| CVE-2026-160555 | brook-web | Unauthenticated OS command injection | CWE-78 | **9.3** Critical | 9.8 Critical | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160555/) · [repo](https://github.com/jennofrie/CVE-2026-160555) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160555) · [VulnCheck](https://www.vulncheck.com/advisories/brook-web-through-1.1-unauthenticated-os-command-injection-via-api-addport) |
| CVE-2026-159420 | Convex Auth | Sign-in rate-limit key bypass | CWE-307 | **9.1** Critical | 7.4 High | Fixed in 0.0.100 | [write-up](https://profexer.cloud/blog/cve-2026-159420/) · [repo](https://github.com/jennofrie/CVE-2026-159420) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-159420) · [VulnCheck](https://www.vulncheck.com/advisories/convex-auth-before-0.0.100-sign-in-rate-limit-bypass-via-password-email-codes) |
| CVE-2026-159421 | Convex Auth | Verification-code brute force (unbound lookup) | CWE-307 | **9.1** Critical | 7.4 High | Fixed in 0.0.98; complete in 0.0.100 ² | [write-up](https://profexer.cloud/blog/cve-2026-159421/) · [repo](https://github.com/jennofrie/CVE-2026-159421) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-159421) · [VulnCheck](https://www.vulncheck.com/advisories/convex-auth-0.0.25-before-0.0.98-account-takeover-via-verification-code-brute-force) |
| CVE-2026-160556 | omxremote | Path traversal file deletion | CWE-22 | **8.8** High | 9.1 Critical | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160556/) · [repo](https://github.com/jennofrie/CVE-2026-160556) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160556) · [VulnCheck](https://www.vulncheck.com/advisories/omxremote-through-0.2.0-path-traversal-via-file-parameter-in-remove) |
| CVE-2026-160237 | PwnDrop | WebDAV PUT file truncation, missing authorisation | CWE-862 | **8.8** High | 8.2 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160237/) · [repo](https://github.com/jennofrie/CVE-2026-160237) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160237) · [VulnCheck](https://www.vulncheck.com/advisories/pwndrop-through-1.0.1-missing-authorization-via-webdav-put-file-truncation) |
| CVE-2026-160445 | Mouthful | Password login bypass on OAuth-only instances | CWE-287 | **8.8** High | 8.2 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160445/) · [repo](https://github.com/jennofrie/CVE-2026-160445) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160445) · [VulnCheck](https://www.vulncheck.com/advisories/mouthful-1.1.1-through-1.2.0-authentication-bypass-via-password-login-on-oauth-only-instances) |
| CVE-2026-160553 | Gossa | Hidden dotfile protection bypass via /rpc | CWE-41 | **8.8** High | 8.2 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160553/) · [repo](https://github.com/jennofrie/CVE-2026-160553) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160553) · [VulnCheck](https://www.vulncheck.com/advisories/gossa-through-1.1.2-hidden-file-protection-bypass-via-rpc-path) |
| CVE-2026-160560 | iot-master | Arbitrary account password reset | CWE-862 | **8.7** High | 8.8 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160560/) · [repo](https://github.com/jennofrie/CVE-2026-160560) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160560) · [VulnCheck](https://www.vulncheck.com/advisories/iot-master-0.7.0-missing-authorization-via-post-api-password-id) |
| CVE-2026-160446 | L-Shop | Payment callback forgery | CWE-345 | **8.7** High | 7.5 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160446/) · [repo](https://github.com/jennofrie/CVE-2026-160446) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160446) · [VulnCheck](https://www.vulncheck.com/advisories/l-shop-1.0.0-beta2-payment-callback-forgery-via-disabled-robokassa-payer) |
| CVE-2026-160552 | canSnippet | Blind SQL injection via tags | CWE-89 | **8.7** High | 7.5 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160552/) · [repo](https://github.com/jennofrie/CVE-2026-160552) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160552) · [VulnCheck](https://www.vulncheck.com/advisories/cansnippet-through-2.0.0-sql-injection-via-tag-parameter-in-tags-php) |
| CVE-2026-160554 | ZanborPanel | SQL injection in Zarinpal callback | CWE-89 | **8.7** High | 7.5 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160554/) · [repo](https://github.com/jennofrie/CVE-2026-160554) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160554) · [VulnCheck](https://www.vulncheck.com/advisories/zanborpanel-through-2.5-sql-injection-via-code-parameter-in-callback-zarinpal-php) |
| CVE-2026-160558 | OSHMI | Local file read via file: scheme bypass | CWE-180 | **8.7** High | 7.5 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160558/) · [repo](https://github.com/jennofrie/CVE-2026-160558) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160558) · [VulnCheck](https://www.vulncheck.com/advisories/oshmi-through-6.32-local-file-read-via-file-scheme-bypass-in-proxy-php) |
| CVE-2026-160839 | madong-admin | Unauthenticated config secret read | CWE-862 | **8.7** High | 7.5 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160839/) · [repo](https://github.com/jennofrie/CVE-2026-160839) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160839) · [VulnCheck](https://www.vulncheck.com/advisories/madong-admin-through-5.1.6-missing-authorization-via-system-config-group-group-code) |
| CVE-2026-160845 | kafe2 | Code execution via unsafe YAML config loading | CWE-502 | **8.5** High | 7.8 High | Fix committed, not yet released ³ | [write-up](https://profexer.cloud/blog/cve-2026-160845/) · [repo](https://github.com/jennofrie/CVE-2026-160845) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160845) · [VulnCheck](https://www.vulncheck.com/advisories/kafe2-through-2.11.0-code-execution-via-unsafe-yaml-loading-of-kafe2-yml) |
| CVE-2026-160846 | CellProfiler | Code execution via classifier model file | CWE-502 | **8.5** High | 7.8 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160846/) · [repo](https://github.com/jennofrie/CVE-2026-160846) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160846) · [VulnCheck](https://www.vulncheck.com/advisories/cellprofiler-through-4.2.9-code-execution-via-filterobjects-classifier-model-file) |
| CVE-2026-161562 | ModelScope | Unsafe deserialisation of MTCNN .npy weights | CWE-502 | **8.5** High | 7.8 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-161562/) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-161562) · [VulnCheck](https://www.vulncheck.com/advisories/modelscope-through-1.40.3-unsafe-deserialization-via-mtcnn-npy-model-weights) |
| CVE-2026-161564 | SpeechBrain | Unsafe deserialisation in k-means checkpoint loader | CWE-502 | **8.5** High | 7.8 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-161564/) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-161564) · [VulnCheck](https://www.vulncheck.com/advisories/speechbrain-through-1.1.2-unsafe-deserialization-via-minibatchkmeanssklearn-checkpoint-loader) |
| CVE-2026-161565 | OCELOT | Unsafe deserialisation of .npz field files | CWE-502 | **8.5** High | 7.8 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-161565/) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-161565) · [VulnCheck](https://www.vulncheck.com/advisories/ocelot-through-26.6.1-unsafe-deserialization-via-read-field-file-npz-files) |
| CVE-2026-160219 | ScadaBR | HTTP Retriever SSRF | CWE-918 | **8.3** High | 7.7 High | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160219/) · [repo](https://github.com/jennofrie/CVE-2026-160219) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160219) · [VulnCheck](https://www.vulncheck.com/advisories/scadabr-through-1.2.0-ssrf-via-datasourceeditdwr-http-retriever-test-methods) |
| CVE-2026-160840 | FS PBX | Cross-tenant bulk domain deletion | CWE-862 | **7.2** High | 8.1 High | Fixed in 2.4.0 | [write-up](https://profexer.cloud/blog/cve-2026-160840/) · [repo](https://github.com/jennofrie/CVE-2026-160840-PoC) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160840) · [VulnCheck](https://www.vulncheck.com/advisories/fs-pbx-before-2.4.0-missing-authorization-via-api-domains-bulk-delete) |
| CVE-2026-160557 | PyScada | Group-permission write bypass | CWE-862 | **7.1** High | 6.5 Medium | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160557/) · [repo](https://github.com/jennofrie/CVE-2026-160557) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160557) · [VulnCheck](https://www.vulncheck.com/advisories/pyscada-through-0.8.3-missing-authorization-via-form-write-property2) |
| CVE-2026-160838 | madong-admin-saas | Menu delete missing authorisation | CWE-862 | **7.1** High | 6.5 Medium | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160838/) · [repo](https://github.com/jennofrie/CVE-2026-160838) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160838) · [VulnCheck](https://www.vulncheck.com/advisories/madong-admin-saas-through-5.2.1-missing-authorization-via-delete-adminapi-system-menu-id) |
| CVE-2026-160561 | iot-master | Unauthenticated file upload | CWE-306 | **6.9** Medium | 6.5 Medium | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160561/) · [repo](https://github.com/jennofrie/CVE-2026-160561) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160561) · [VulnCheck](https://www.vulncheck.com/advisories/iot-master-0.7.0-unauthenticated-file-upload-via-post-api-upload) |
| CVE-2026-160559 | OSHMI | Blind SQL injection in tagfind | CWE-89 | **6.9** Medium | 5.3 Medium | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-160559/) · [repo](https://github.com/jennofrie/CVE-2026-160559) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160559) · [VulnCheck](https://www.vulncheck.com/advisories/oshmi-through-6.32-sql-injection-via-q-parameter-in-tagfind-php) |
| CVE-2026-158826 ¹ | Flextype CMS | Entries REST API incorrect authorisation | CWE-863 | **5.3** Medium | 5.4 Medium | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-158826/) · [repo](https://github.com/jennofrie/cve-2026-158826) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-158826) · [VulnCheck](https://www.vulncheck.com/advisories/flextype-cms-through-1.0.0-alpha.3-incorrect-authorization-via-entries-rest-api) |
| CVE-2026-161563 | MyBibliotheca | SSRF via redirect in cover replacement | CWE-918 | **5.3** Medium | 4.3 Medium | No fix listed on record | [write-up](https://profexer.cloud/blog/cve-2026-161563/) | [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-161563) · [VulnCheck](https://www.vulncheck.com/advisories/mybibliotheca-through-3.0.4-ssrf-via-redirect-in-replace-cover-new-cover-url) |

¹ The CVE record credits the handle **Profex0r** rather than the full name.
² GHSA-jrf4-9rqv-jq54, a follow-up advisory credited to another researcher, found the 0.0.98 fix incomplete. Upgrade to 0.0.100 or later. Details are in the [Convex section](#convex-auth-advisories).
³ Fix committed upstream on 28 Dec 2026 ([5d8e771](https://github.com/PhiLFitters/kafe2/commit/5d8e771)). The latest release, v2.11.0, is still affected.

---

## Convex Auth advisories

Three advisories in `@convex-dev/auth`, each fixed by the maintainer (Nicolas Ettlin, credited as remediation developer on all three CVE records).

### CVE-2026-159417: cross-channel parameter confusion account takeover (fixed in 0.0.99)

- **Package & scope:** `@convex-dev/auth` `< 0.0.99` (patched in `0.0.99`; official affected range per cveawg: `< 0.0.99`)
- **Weakness & score:** `CWE-287` Improper Authentication · CVSS v4.0 **9.3 Critical** · CVSS v3.1 **9.1 Critical**
- **References:** [Official CVE record](https://www.cve.org/CVERecord?id=CVE-2026-159417) · [GHSA-v5f6-vr9p-5pr6](https://github.com/convex/convex-auth/security/advisories/GHSA-v5f6-vr9p-5pr6) · [Fix commit a0474d3](https://github.com/convex/convex-auth/commit/a0474d3b8fa2757fb2c24915603e65aaea94c88a) · [Full write-up](https://profexer.cloud/blog/cve-2026-159417/)

**Root cause**
In `src/server/implementation/mutations/createVerificationCode.ts` (tag `v0.0.98`), `createVerificationCodeImpl()` accepted `email` and `phone` as two independent optional parameters. Account lookup used `email ?? phone!` (line 48), but the code generator received the entire `{ email, phone }` object (line 72) and stored both values verbatim as `emailVerified` and `phoneVerified` columns on one verification-code row (lines 109–110).

On redemption, `verifyCodeOnly()` in `verifyCodeAndSignIn.ts` (lines 237–256) built the verification `profile` from both `emailVerified` and `phoneVerified` on the row without filtering either flag by the delivering channel's `methodProvider.type`. Because those columns store the identifier strings themselves, a code delivered through an email provider could also carry and assert an unverified phone identifier as verified (and symmetrically on a phone provider with an email flag). In an application configured with a phone (SMS) sign-in provider, that cross-channel flag confusion enabled unauthenticated account takeover or binding an arbitrary phone number as verified.

**Affected configurations**
- Affected: `@convex-dev/auth < 0.0.99` with a phone sign-in provider (`type: "phone"`) configured alongside email code sign-in.
- Not affected: applications without a phone sign-in provider, and `@convex-dev/auth` 2.x (no phone login support).

**Upstream fix & remediation**
Fix commit [`a0474d3`](https://github.com/convex/convex-auth/commit/a0474d3b8fa2757fb2c24915603e65aaea94c88a) (released in **`0.0.99`**) resolves a single channel-correct `identifier` (`provider.type === "email" ? email : phone`), rejects non-code providers, derives lookup, profile and stored verification fields solely from that identifier, and filters `emailVerified` / `phoneVerified` by `methodProvider.type` during redemption.

Upgrade with `npm install @convex-dev/auth@^0.0.99` and redeploy. Self-hosted and local deployments do not receive Convex cloud runtime mitigations and must upgrade the package dependency directly (modifying the library via patching tools also bypasses pattern mitigations).

### CVE-2026-159420: sign-in rate-limit key bypass (fixed in 0.0.100)

- **Package & scope:** `@convex-dev/auth` `< 0.0.100` (patched in `0.0.100`)
- **Weakness & score:** `CWE-307` Improper Restriction of Excessive Authentication Attempts · CVSS v4.0 **9.1 Critical** · CVSS v3.1 **7.4 High**
- **References:** [Official CVE record](https://www.cve.org/CVERecord?id=CVE-2026-159420) · [GHSA-2rvq-qw9x-f762](https://github.com/convex/convex-auth/security/advisories/GHSA-2rvq-qw9x-f762) · [Fix commit 7a5faf91](https://github.com/convex/convex-auth/commit/7a5faf91323a411acb3cfea4faa96c74cc480769) · [Full write-up](https://profexer.cloud/blog/cve-2026-159420/)

**Root cause**
In `src/server/implementation/mutations/verifyCodeAndSignIn.ts` (tag `v0.0.99`, lines 45–74), `verifyCodeAndSignInImpl()` computed the rate-limit `identifier` directly from the raw client-supplied string `args.params.email ?? args.params.phone`. Both `isSignInRateLimited(ctx, identifier, config)` and `recordFailedSignIn(ctx, identifier, config)` operated on that client-controlled string.

Meanwhile, `verifyCodeOnly()` (lines 172–181) resolved and bound the verification code to the target account (`args.accountId` directly, skipping the `providerAccountId !== identifier` comparison whenever `args.accountId` was supplied) or used a profile email after normalization. Where an application's `profile` function normalized email (such as trimming or lowercasing) or in `accountId`-bound code flows, different client-supplied `params.email` strings mapped to the same underlying account while occupying separate rate-limit buckets — letting failed attempts accumulate on throwaway keys so the real account's limiter never tripped.

**Affected configurations**
- Requires `verify` or `reset` code flows on the credentials provider (or custom `ConvexCredentials` email/phone code flows) with a `profile` function returning a value that can differ from client `params.email`, or an account-bound `accountId` flow where `params.email` decouples from `accountId`, plus knowledge of the victim's email.
- Not affected per upstream GHSA: default credentials-provider usage returning `params.email` unchanged without `verify`/`reset`, OAuth/OIDC/Anonymous-only or standalone email/phone OTP-only setups, and `@convex-dev/auth` `2.0.0+`.

**Upstream fix & remediation**
Fix commit [`7a5faf91`](https://github.com/convex/convex-auth/commit/7a5faf91323a411acb3cfea4faa96c74cc480769) (released in **`0.0.100`**) derives the rate-limit `identifier` from the target account record itself — `(await ctx.db.get(args.accountId))?.providerAccountId` — whenever `args.accountId` is present, and adds type validation for `code`, `email` and `phone` parameters before computing the canonical identifier.

Upgrade with `npm install @convex-dev/auth@^0.0.100` and redeploy. Cloud, self-hosted and local deployments run this code inside their own Convex deployment, so all must update the package dependency. Upstream also suggests reviewing `auth:signIn` call volume for unusual spikes.

### CVE-2026-159421: unbound verification-code brute force via rate-limit skip (fixed in 0.0.98, completed in 0.0.100)

- **Package & scope:** `@convex-dev/auth` `0.0.25` up to `< 0.0.98` (first installable fixed release: `0.0.98`)
- **Weakness & score:** `CWE-307` Improper Restriction of Excessive Authentication Attempts · CVSS v4.0 **9.1 Critical** · CVSS v3.1 **7.4 High**
- **References:** [Official CVE record](https://www.cve.org/CVERecord?id=CVE-2026-159421) · [GHSA-hmvv-g278-4x95](https://github.com/convex/convex-auth/security/advisories/GHSA-hmvv-g278-4x95) · [Fix commit 5a14a6d](https://github.com/convex/convex-auth/commit/5a14a6df2ef68bf6eead2a00d1df76c957af13ad) · [Full write-up](https://profexer.cloud/blog/cve-2026-159421/)

> **Follow-up (added 30 Dec 2026):** the maintainer later published [GHSA-jrf4-9rqv-jq54](https://github.com/convex/convex-auth/security/advisories/GHSA-jrf4-9rqv-jq54), "incomplete fix for GHSA-hmvv-g278-4x95", credited to another researcher. It lists `>= 0.0.97, < 0.0.100` as vulnerable and `0.0.100` as patched. **Upgrade to 0.0.100 or later.** The original write-up below is unchanged.

**Root cause**
Three properties in `@convex-dev/auth` combined to allow unauthenticated brute force of low-entropy verification codes:
1. **Rate limiting skipped when identifier is undefined:** in `verifyCodeAndSignIn.ts` (tag `v0.0.96`, lines 41–70), both `isSignInRateLimited` and `recordFailedSignIn` sat inside `if (identifier !== undefined)`. Omitting both `email` and `phone` from `params` made `identifier === undefined` and bypassed rate-limit checks and failure recording. `signIn.ts:57–65` also routed `provider === null` calls with a `code` directly to code verification.
2. **Global lookup by code hash alone:** `verifyCodeOnly()` (lines 120–135) looked up the verification-code row solely by `sha256(code)` in the global `code` index, without an account or identifier predicate in the query.
3. **Pass-through verifier check and low-entropy codes:** the `verificationCode.verifier !== verifier` check (line 132) passed whenever `verifier` was unset on the row and omitted by the caller, and pre-fix code had no minimum-entropy guard for unbound codes. A matching live code was consumed and returned its owning `userId`, issuing a session for that account.

**Affected configurations**
- Applications using email/phone verification codes with custom short low-entropy `generateVerificationToken` codes and code rows without a separate `verifier` value.
- Not affected per upstream GHSA: OAuth, OIDC, `Anonymous`-only, or default non-`verify`/`reset` flows, `@convex-dev/auth` `2.0.0-alpha.1+`, and high-entropy default tokens when properly bound.

**Upstream fix & remediation**
Fix commit [`5a14a6d`](https://github.com/convex/convex-auth/commit/5a14a6df2ef68bf6eead2a00d1df76c957af13ad) (published in **`0.0.98`**) adds three defenses inside code verification: rejects low-entropy codes (`< 20` characters) when neither `accountId` nor `identifier` is supplied and no `verifier` protects the code; rejects `args.accountId` mismatch with the code row's `accountId`; and rejects `identifier` mismatch with `account.providerAccountId`. `accountId` is also threaded through from `signIn.ts`.

Upgrade with `npm install @convex-dev/auth@^0.0.98` and use high-entropy custom token generators. Do not pin `0.0.97` — upstream published that tag to npm without build output, making `0.0.98` the first installable fixed release.

---

## Certifications

Each entry links to the issuer's own verification page. For SecOps Group certificates, enter the certificate ID and the first name **Jennofrie** at the validation page.

| Credential | Issuer | Verify |
|---|---|---|
| Certified Professional Penetration Tester (eCPPT) | INE Security | [certs.ine.com](https://certs.ine.com/89ec98fb-ee5b-4118-a032-20dbb3a9d171) |
| Web Application Penetration Tester eXtreme (eWPTX) | INE Security | [certs.ine.com](https://certs.ine.com/306cc982-e8bc-48ad-a600-4e530b4c1d80) |
| Certified Active Directory Pentesting eXpert v2 (C-ADPenX), passed with Merit | The SecOps Group | [pentestingexams.com](https://pentestingexams.com/certificate-validation/), ID 12229879 |
| Certified AppSec Pentester (CAPen), passed with Merit | The SecOps Group | [pentestingexams.com](https://pentestingexams.com/certificate-validation/), ID 12225617 |
| Certified Red Team Analyst (CRTA) | CyberWarFare Labs | [labs.cyberwarfare.live](https://labs.cyberwarfare.live/credential/achievement/69fd6f31bda8afb3718ce6f2) |
| Certified Active Directory Red Team Specialist (AD-RTS) | CyberWarFare Labs | [labs.cyberwarfare.live](https://labs.cyberwarfare.live/credential/achievement/6b2153e1ac50ea85f6effa8d) |
| Certified Multi-Cloud Red Team Analyst (MCRTA) | CyberWarFare Labs | [labs.cyberwarfare.live](https://labs.cyberwarfare.live/credential/achievement/6a0242691b56196d1f23a2c8) |

**AI security & red-team training**

| Credential | Issuer | Verify |
|---|---|---|
| Certified Agentic AI Pentester (C-AgAIPen) | The SecOps Group | [pentestingexams.com](https://pentestingexams.com/certificate-validation/), ID 12246112 |
| Offensive Cyber Operations with AI (OCO-AI) | CyberWarFare Labs | [labs.cyberwarfare.live](https://labs.cyberwarfare.live/credential/achievement/6b21ca21f35c64680ada0188) |

**Pro Lab certificates of completion**

Hack The Box Pro Labs are multi-host enterprise networks completed end to end. Hack The Box issues certificates of completion for them, not certifications. Verify at [hackthebox.com/certificates](https://www.hackthebox.com/certificates) with the certificate ID.

| Pro Lab | Issuer | Certificate ID |
|---|---|---|
| RastaLabs | Hack The Box | HTBCERT-296A651CA8 |
| Dante | Hack The Box | HTBCERT-03F5810A25 |
| Mythical | Hack The Box | HTBCERT-9C333C784A |

---

## Independent indexes and coverage

These public indexes list every CVE that credits a given name. They update on their own, so their counts can trail new publications by a few days.

- **GCVE:** [Jennofrie Daguil](https://db.gcve.eu/credits/Jennofrie%20Daguil) · [Profex0r](https://db.gcve.eu/credits/Profex0r)
- **CIRCL Vulnerability-Lookup:** [Jennofrie Daguil](https://cve.circl.lu/credits/Jennofrie%20Daguil) · [Profex0r](https://cve.circl.lu/credits/Profex0r)
- **Third-party analysis:** [Rescana on the Convex Auth account-takeover advisories](https://www.rescana.com/post/convex-auth-account-takeover-phone-sign-in-verification-code-brute-force-upgrade-now)

---

## Disclosure

I report vulnerabilities privately first, normally through the vendor's security contact or a GitHub security advisory, with a 90-day default disclosure window. Full policy: [profexer.cloud/disclosure](https://profexer.cloud/disclosure).

## Contact

Use the contact details on the [disclosure page](https://profexer.cloud/disclosure), or message me on [LinkedIn](https://www.linkedin.com/in/jennofrie-daguil-194198398).
