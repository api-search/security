---
api_specs:
- filename: whisky-hunter-auctions-api-openapi.yml
  format: yaml
  label: Whisky Hunter Auctions API
  slug: whisky-hunter-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisky-hunter/openapi/whisky-hunter-auctions-api-openapi.yml
- filename: whisky-hunter-distilleries-api-openapi.yml
  format: yaml
  label: Whisky Hunter Distilleries API
  slug: whisky-hunter-distilleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisky-hunter/openapi/whisky-hunter-distilleries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: whiskyhunter.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 09:40:50 2027 GMT
  host: whiskyhunter.net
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
name: Whisky Hunter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whisky Hunter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Whisky Hunter
provider_slug: whisky-hunter
slug: whisky-hunter-domain-security
source_filename: whisky-hunter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whiskyhunter.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 09:40:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: whiskyhunter.net\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whisky-hunter/security/whisky-hunter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Whisky
- Spirits
- Auctions
- Market Data
- Collectors
- Investor
---
