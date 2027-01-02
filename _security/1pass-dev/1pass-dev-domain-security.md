---
api_specs:
- filename: 1pass-dev-developer-api-openapi.yml
  format: yaml
  label: 1pass Developer API
  slug: 1pass-dev-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-developer-api-openapi.yml
- filename: 1pass-dev-devices-api-openapi.yml
  format: yaml
  label: 1pass Devices API
  slug: 1pass-dev-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-devices-api-openapi.yml
- filename: 1pass-dev-oauth-2-0-api-openapi.yml
  format: yaml
  label: 1pass OAuth 2.0 API
  slug: 1pass-dev-oauth-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oauth-2-0-api-openapi.yml
- filename: 1pass-dev-oauth-2-0-qr-login-api-openapi.yml
  format: yaml
  label: 1pass OAuth 2.0 / QR Login API
  slug: 1pass-dev-oauth-2-0-qr-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oauth-2-0-qr-login-api-openapi.yml
- filename: 1pass-dev-oidc-api-openapi.yml
  format: yaml
  label: 1pass OIDC API
  slug: 1pass-dev-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oidc-api-openapi.yml
- filename: 1pass-dev-passkey-api-openapi.yml
  format: yaml
  label: 1pass Passkey API
  slug: 1pass-dev-passkey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-passkey-api-openapi.yml
- filename: 1pass-dev-personal-api-api-openapi.yml
  format: yaml
  label: 1pass Personal API
  slug: 1pass-dev-personal-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-personal-api-api-openapi.yml
- filename: 1pass-dev-push-api-openapi.yml
  format: yaml
  label: 1pass Push API
  slug: 1pass-dev-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-push-api-openapi.yml
- filename: 1pass-dev-qr-login-internal-mobile-app-api-openapi.yml
  format: yaml
  label: 1pass QR Login (Internal — Mobile App) API
  slug: 1pass-dev-qr-login-internal-mobile-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-qr-login-internal-mobile-app-api-openapi.yml
- filename: 1pass-dev-session-api-openapi.yml
  format: yaml
  label: 1pass Session API
  slug: 1pass-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-session-api-openapi.yml
- filename: 1pass-dev-sso-api-openapi.yml
  format: yaml
  label: 1pass SSO API
  slug: 1pass-dev-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-sso-api-openapi.yml
- filename: 1pass-dev-verification-api-openapi.yml
  format: yaml
  label: 1pass Verification API
  slug: 1pass-dev-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 1pass.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 31 13:07:33 2027 GMT
  host: 1pass.dev
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 1pass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 1pass, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 1pass
provider_slug: 1pass-dev
slug: 1pass-dev-domain-security
source_filename: 1pass-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 1pass.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:07:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: 1pass.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/1pass-dev/security/1pass-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Identity
- Authentication
- OAuth
- OpenID Connect
- Passkeys
- Social Login
- SSO
- MCP
- South Korea
---
