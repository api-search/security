---
api_specs:
- filename: trengy-io-account-api-openapi.yml
  format: yaml
  label: Trengy Account API
  slug: trengy-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengy-io/openapi/trengy-io-account-api-openapi.yml
- filename: trengy-io-energy-api-openapi.yml
  format: yaml
  label: Trengy Energy API
  slug: trengy-io-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengy-io/openapi/trengy-io-energy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trengy.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 07:58:24 2027 GMT
  host: trengy.io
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
name: Trengy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trengy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trengy
provider_slug: trengy-io
slug: trengy-io-domain-security
source_filename: trengy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trengy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:58:24 2027 GMT\n  hsts: false\ndomains:\n- domain: trengy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trengy-io/security/trengy-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Tron Energy
- USDT transfers
- Telegram Bot
- Energy Rental
- TRON
- MCP
- Blockchain
---
