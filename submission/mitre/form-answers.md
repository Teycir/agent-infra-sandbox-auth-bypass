# MITRE CNA-LR CVE ID request — SUBMITTED

**Status: SUBMITTED 2026-12-02T14:40:20Z — CAN `CAN-2026-2046430`.**
API confirmed: `POST /api/cve/CAN-2026-2046430/cna` → 200,
"submission was successfully created. We will notify you by email about new activity."
Awaiting CNA-LR review; the real `CVE-YYYY-NNNNN` is assigned later — watch the CAN link
and email for "YOUR REQUEST WAS ACCEPTED AND ASSIGNED THIS CVE ID".

Portal: <https://mitre.github.io/mitre-cve-roles/cve-id-request/>
(Entry point: <https://cveform.mitre.org/> → "CVE ID Requests" → "Go to web form")

Fallback because VulnCheck could not assign: MITRE CNA-LR assigns CVE IDs directly when no CNA
covers the product. `agent-infra/sandbox` has no CNA, no `SECURITY.md`, no GitHub private
advisory — MITRE is the correct channel.

## Portal flow (do these in order)

1. Open the portal → click **"Login with Google"** (lower left; Production environment only).
   Sign in with your Google account (popup). GitLab.com login also works.
2. After login, click **"Reserve One CAN"**.
3. You get a tracking number `CAN-2026-#######` — **NOT** a CVE ID. Do not publish it.
4. Click the CAN link in the ID column of the table.
5. Fill the vulnerability record (fields below). Minimum required by MITRE:
   Problem types, Vendor or project, Product name, Version, Vulnerability Description,
   References URL. CVSS is optional but include it — it speeds review.
6. Click **Submit Request**.
7. In the coming days, reopen the CAN link and look for
   **"YOUR REQUEST WAS ACCEPTED AND ASSIGNED THIS CVE ID"** — that is the real CVE ID.

## Field values (Vulnogram record form)

### Problem types (CWE)

- `CWE-288` — Authentication Bypass Using an Alternate Path or Channel
- `CWE-306` — Missing Authentication for Critical Function

### Vendor or project

`agent-infra` — https://github.com/agent-infra/sandbox
(organization behind the AIO Sandbox project; container images published to GHCR)

### Product name

`agent-infra/sandbox` — container image / nginx gateway
Package: `ghcr.io/agent-infra/sandbox`

### Version(s)

- `1.11.0` — affected (verified live)
  - Tag digest `sha256:6328d7fd2f0ff0b4c147c3d05b3df1ce331f4a482eb6e550ecd64ed1fcf906e7`
  - Image ID `sha256:c8c90673082b6d4bf6517bda004cbf8b6059fd17a0866d1971e17cce3da18ee9`
  - `latest` resolved to the same digest at test time
- Later versions: none released — upstream HEAD `7f1afaf8d82bd30531a19caeb1a24dfebbc97d8c`
  still vulnerable (re-checked 2026-12-02: zero new commits, `latest` digest unchanged)

### Vulnerability Description (paste verbatim)

The nginx gateway in `ghcr.io/agent-infra/sandbox:1.11.0` selects its auth workflow with a
`map` keyed on `"$request_method:$request_uri"`. `$request_uri` includes the query string, so
a `GET` request whose query ends in a static-asset extension (e.g. `?x=.json`) matches the
no-auth regex and is proxied by `@proxy_without_auth`, which has no `auth_request` directive.
The `aiod` backend does not re-validate the API key.

An unauthenticated network attacker can:

1. download arbitrary backend-readable files via `/v1/file/download`
   (`GET /v1/file/download?path=/etc/passwd&x=.json` → 200, byte-for-byte),
2. create a shell session via `/v1/shell/terminal-url?x=.json` and connect the WebSocket
   `/v1/shell/ws` with no `Authorization` header (`101 Switching Protocols`),
3. execute commands as `gem` and escalate to root inside the container via passwordless
   `sudo` (`sudo -n id` → `uid=0(root)`), i.e. full container filesystem access as root.

The bypass is GET-only; `POST` endpoints (e.g. `/v1/shell/exec`) still return `401`.
`SANDBOX_API_KEY` provides no protection on this path.

CVSS 3.1: 9.8 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`
(assessed against the sandbox security boundary; host-level compromise is not claimed).

Root cause: `/opt/gem/nginx-server-active.conf` (sha256
`767145b6d19d4ce847400ac6ca4b6d9c7a5c8b3043133d1c1e4705600acaaf68`):

```nginx
map "$request_method:$request_uri" $target_workflow {
    default @proxy_with_auth;
    "GET:/v1/ping" @proxy_without_auth;
    "~*^GET:.+\.(js|css|svg|woff|json|ico|png|jpg|jpeg|gif|webp|wasm|ttf|woff2)$" @proxy_without_auth;
}
```

The regex is anchored to the end of `$request_uri` (which includes `?args`), so an
attacker-controlled query parameter ending in `.json` satisfies it and selects
`@proxy_without_auth`, skipping `auth_request` entirely.

Suggested fix: key the map on `$uri` (no arguments) or strip the query string before
matching; do not route requests carrying a query string to the static-asset no-auth
location; re-validate the API key in `aiod` for every route; require auth for
`/v1/shell/*`; remove passwordless `sudo`.

### Metrics

CVSS v3.1 — vector `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`, base score 9.8 (Critical).
If the form offers CVSS 4.0 instead, use the calculator at https://www.first.org/cvss/calculator/4.0
— equivalent metrics: AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N (≈ 9.3).

### References (add each URL)

- https://github.com/agent-infra/sandbox — upstream repository
- https://github.com/Teycir/agent-infra-sandbox-auth-bypass — reproduction package, evidence,
  vendor-contact proof and disclosure timeline
- https://nginx.org/en/docs/http/ngx_http_core_module.html#var_request_uri — nginx
  `$request_uri` includes the query string
- https://cwe.mitre.org/data/definitions/288.html — CWE-288
- https://cwe.mitre.org/data/definitions/306.html — CWE-306

### Credits / reporter

`Teycir` — https://github.com/Teycir — teycir@protonmail.com (independent security researcher)

### Other fields the form may ask

- **Vendor notified?** Yes — email 2026-11-21T21:03:02Z to maintainer addresses via Proton
  Mail (Message-ID `<jpAy0C6IXxtOtu8j4Kqu9L-j6VTA8au-BNrgO-HwvgQamD6IbNYKleWkTWxrA4aAkF9thHjRpSn1T3Y7av9FLb4jA8o6US9TtC6U1iWFrH4=@protonmail.com>`).
  No reply; one Cc bounced 550. No `SECURITY.md` or private reporting channel exists.
- **Publicly disclosed?** Yes — repro package is public (no weaponized exploit; evidence +
  vendor-contact proof + timeline).
- **Prior CNA submission?** VulnCheck report `3fd9874f-480e-49c5-868a-2b0bf24d1a6b`
  submitted 2026-11-26T13:05:50Z; CVE assignment unavailable via VulnCheck.
- **Discovery date:** 2026-11-21 · **Vendor contact date:** 2026-11-21T21:03:02Z

## After submission

- Record the `CAN-2026-#######` number now; the real `CVE-YYYY-NNNNN` comes later.
- When assigned, update `TIMELINE.md`, `VENDOR-CONTACT.md`, README status (`CVE | none assigned`
  → the real ID), and the CVE JSON draft.
- Do NOT propose any embargo deadline — timing is deferred to vendor/CNA.
