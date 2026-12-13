---
api_specs:
- filename: stooq-q-api-openapi.yml
  format: yaml
  label: Stooq Q API
  slug: stooq-q-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stooq/openapi/stooq-q-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: stooq.com
  spf: true
hosts:
- host: www.stooq.com
  https: false
- host: stooq.com
  https: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stooq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stooq, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stooq
provider_slug: stooq
slug: stooq-domain-security
source_filename: stooq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stooq.com\n  https: false\n- host: stooq.com\n  https: false\ndomains:\n- domain: stooq.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stooq/security/stooq-domain-security.yml
summary_line: DMARC
tags:
- Fintech
- Market Data
- Stocks
- Indices
- Currency
- Cryptocurrency
- Commodities
- Historical Data
- Free
---
