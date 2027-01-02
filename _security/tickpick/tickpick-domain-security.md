---
api_specs:
- filename: tickpick-catalog-api-openapi.yml
  format: yaml
  label: TickPick Catalog API
  slug: tickpick-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickpick/openapi/tickpick-catalog-api-openapi.yml
- filename: tickpick-inventory-api-openapi.yml
  format: yaml
  label: TickPick Inventory API
  slug: tickpick-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickpick/openapi/tickpick-inventory-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tickpick.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb 10 03:16:49 2027 GMT
  host: www.tickpick.com
  hsts: null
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TickPick Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TickPick, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TickPick
provider_slug: tickpick
slug: tickpick-domain-security
source_filename: tickpick-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tickpick.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 03:16:49 2027 GMT\n  hsts: null\ndomains:\n- domain: tickpick.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickpick/security/tickpick-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Ticketing
- Ticket Marketplace
- Live Events
- Concerts
- Sports
- Ticket Brokers
- Inventory
---
