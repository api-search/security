---
api_specs:
- filename: bargo-congress-trades-api-members-api-openapi.yml
  format: yaml
  label: Bargo Congress Trades API Members API
  slug: bargo-congress-trades-api-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bargo-congress-trades-api/openapi/bargo-congress-trades-api-members-api-openapi.yml
- filename: bargo-congress-trades-api-statistics-api-openapi.yml
  format: yaml
  label: Bargo Congress Trades API Statistics API
  slug: bargo-congress-trades-api-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bargo-congress-trades-api/openapi/bargo-congress-trades-api-statistics-api-openapi.yml
- filename: bargo-congress-trades-api-trades-api-openapi.yml
  format: yaml
  label: Bargo Congress Trades API Trades API
  slug: bargo-congress-trades-api-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bargo-congress-trades-api/openapi/bargo-congress-trades-api-trades-api-openapi.yml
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
  domain: bargo.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 06:13:27 2027 GMT
  host: www.bargo.ai
  hsts: false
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
name: Bargo Congress Trades API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bargo Congress Trades API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bargo Congress Trades API
provider_slug: bargo-congress-trades-api
slug: bargo-congress-trades-api-domain-security
source_filename: bargo-congress-trades-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bargo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 06:13:27 2027 GMT\n  hsts: false\ndomains:\n- domain: bargo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bargo-congress-trades-api/security/bargo-congress-trades-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Congress
- Finance
- Stocks
- Government
- Stock Act
- MCP
- Congressional Trading
- Financial Disclosure
- Market Data
- Public Data
- Open Data
---
