---
api_specs:
- filename: hanko-audit-logs-api-openapi.yml
  format: yaml
  label: Hanko Audit Logs API
  slug: hanko-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-audit-logs-api-openapi.yml
- filename: hanko-credentials-api-openapi.yml
  format: yaml
  label: Hanko Credentials API
  slug: hanko-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-credentials-api-openapi.yml
- filename: hanko-email-management-api-openapi.yml
  format: yaml
  label: Hanko Email Management API
  slug: hanko-email-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-email-management-api-openapi.yml
- filename: hanko-login-api-openapi.yml
  format: yaml
  label: Hanko Login API
  slug: hanko-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-login-api-openapi.yml
- filename: hanko-metrics-api-openapi.yml
  format: yaml
  label: Hanko Metrics API
  slug: hanko-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-metrics-api-openapi.yml
- filename: hanko-mfa-api-openapi.yml
  format: yaml
  label: Hanko Mfa API
  slug: hanko-mfa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-mfa-api-openapi.yml
- filename: hanko-passcode-api-openapi.yml
  format: yaml
  label: Hanko Passcode API
  slug: hanko-passcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-passcode-api-openapi.yml
- filename: hanko-password-api-openapi.yml
  format: yaml
  label: Hanko Password API
  slug: hanko-password-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-password-api-openapi.yml
- filename: hanko-saml-api-openapi.yml
  format: yaml
  label: Hanko SAML API
  slug: hanko-saml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-saml-api-openapi.yml
- filename: hanko-session-management-api-openapi.yml
  format: yaml
  label: Hanko Session Management API
  slug: hanko-session-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-session-management-api-openapi.yml
- filename: hanko-sessions-api-openapi.yml
  format: yaml
  label: Hanko Sessions API
  slug: hanko-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-sessions-api-openapi.yml
- filename: hanko-status-api-openapi.yml
  format: yaml
  label: Hanko Status API
  slug: hanko-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-status-api-openapi.yml
- filename: hanko-third-party-api-openapi.yml
  format: yaml
  label: Hanko Third Party API
  slug: hanko-third-party-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-third-party-api-openapi.yml
- filename: hanko-token-api-openapi.yml
  format: yaml
  label: Hanko Token API
  slug: hanko-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-token-api-openapi.yml
- filename: hanko-transaction-api-openapi.yml
  format: yaml
  label: Hanko Transaction API
  slug: hanko-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-transaction-api-openapi.yml
- filename: hanko-user-management-api-openapi.yml
  format: yaml
  label: Hanko User Management API
  slug: hanko-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-user-management-api-openapi.yml
- filename: hanko-user-metadata-management-api-openapi.yml
  format: yaml
  label: Hanko User Metadata Management API
  slug: hanko-user-metadata-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-user-metadata-management-api-openapi.yml
- filename: hanko-users-api-openapi.yml
  format: yaml
  label: Hanko Users API
  slug: hanko-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-users-api-openapi.yml
- filename: hanko-webauthn-api-openapi.yml
  format: yaml
  label: Hanko Webauthn API
  slug: hanko-webauthn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-webauthn-api-openapi.yml
- filename: hanko-webhooks-api-openapi.yml
  format: yaml
  label: Hanko Webhooks API
  slug: hanko-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-webhooks-api-openapi.yml
- filename: hanko-well-known-api-openapi.yml
  format: yaml
  label: Hanko .well-known API
  slug: hanko-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanko/openapi/hanko-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hanko.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
hosts:
- cert_expires: Mar  8 03:15:37 2027 GMT
  host: www.hanko.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 09:43:01 2027 GMT
  host: docs.hanko.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 01:51:01 2027 GMT
  host: passkeys.hanko.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hanko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hanko, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hanko
provider_slug: hanko
slug: hanko-domain-security
source_filename: hanko-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hanko.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:15:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.hanko.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:43:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: passkeys.hanko.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 01:51:01 2027 GMT\n  hsts: null\ndomains:\n- domain: hanko.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hanko/security/hanko-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Passkeys
- WebAuthn
- FIDO2
- Identity
- OAuth
- SAML
- Passwordless
- Open Source
- Identity Federation
---
