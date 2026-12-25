---
api_specs:
- filename: merit-systems-balances-api-openapi.yml
  format: yaml
  label: Merit Systems Balances API
  slug: merit-systems-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merit-systems/openapi/merit-systems-balances-api-openapi.yml
- filename: merit-systems-invite-codes-api-openapi.yml
  format: yaml
  label: Merit Systems Invite Codes API
  slug: merit-systems-invite-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merit-systems/openapi/merit-systems-invite-codes-api-openapi.yml
- filename: merit-systems-organizations-api-openapi.yml
  format: yaml
  label: Merit Systems Organizations API
  slug: merit-systems-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merit-systems/openapi/merit-systems-organizations-api-openapi.yml
- filename: merit-systems-payments-api-openapi.yml
  format: yaml
  label: Merit Systems Payments API
  slug: merit-systems-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merit-systems/openapi/merit-systems-payments-api-openapi.yml
- filename: merit-systems-search-api-openapi.yml
  format: yaml
  label: Merit Systems Search API
  slug: merit-systems-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merit-systems/openapi/merit-systems-search-api-openapi.yml
- filename: merit-systems-send-api-openapi.yml
  format: yaml
  label: Merit Systems Send API
  slug: merit-systems-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merit-systems/openapi/merit-systems-send-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: merit.systems
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentcash.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 02:18:31 2027 GMT
  host: merit.systems
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  1 22:45:52 2027 GMT
  host: api.merit.systems
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 16:26:45 2027 GMT
  host: agentcash.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Merit Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Merit Systems, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Merit Systems
provider_slug: merit-systems
slug: merit-systems-domain-security
source_filename: merit-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: merit.systems\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 02:18:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.merit.systems\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:45:52 2027 GMT\n  hsts: null\n- host: agentcash.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 16:26:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: merit.systems\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: agentcash.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/merit-systems/security/merit-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agentic Commerce
- Payments
- x402
- Micropayments
- MCP
- Stablecoins
- API Discovery
- Open Source
- Developer Tools
- Fintech
---
