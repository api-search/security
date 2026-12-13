---
api_specs:
- filename: tickermint-cards-openapi-generated.yml
  format: yaml
  label: TickerMint API
  slug: tickermint-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickermint-cards/openapi/_ae-authored/tickermint-cards-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tickermint.cards
  spf: true
hosts:
- cert_expires: Jan 26 22:57:04 2027 GMT
  host: tickermint.cards
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TickerMint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TickerMint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TickerMint
provider_slug: tickermint-cards
slug: tickermint-cards-domain-security
source_filename: tickermint-cards-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tickermint.cards\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 22:57:04 2027 GMT\n  hsts: false\ndomains:\n- domain: tickermint.cards\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickermint-cards/security/tickermint-cards-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Trading Cards
- Pricing Data
- JSON
- CSV
---
