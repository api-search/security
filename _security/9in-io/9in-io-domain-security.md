---
api_specs:
- filename: 9in-io-sessions-api-openapi.yml
  format: yaml
  label: 9in Sessions API
  slug: 9in-io-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/9in-io/openapi/9in-io-sessions-api-openapi.yml
- filename: 9in-io-users-api-openapi.yml
  format: yaml
  label: 9in Users API
  slug: 9in-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/9in-io/openapi/9in-io-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 9in.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 18:51:55 2027 GMT
  host: 9in.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 9in Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 9in, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: 9in
provider_slug: 9in-io
slug: 9in-io-domain-security
source_filename: 9in-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 9in.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:51:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 9in.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/9in-io/security/9in-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Identity
- OAuth
- OpenID Connect
- SSO
- Passkeys
- MCP
- Developer Tools
- User Management
- Company
---
