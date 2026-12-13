---
api_specs:
- filename: ravn-exchange-openapi-generated.yml
  format: yaml
  label: RAVN API
  slug: ravn-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravn-exchange/openapi/_ae-authored/ravn-exchange-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: ravn.exchange
  spf: true
hosts:
- cert_expires: Jan 19 09:40:14 2027 GMT
  host: ravn.exchange
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RAVN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RAVN, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RAVN
provider_slug: ravn-exchange
slug: ravn-exchange-domain-security
source_filename: ravn-exchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ravn.exchange\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 09:40:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ravn.exchange\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ravn-exchange/security/ravn-exchange-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Cryptocurrency
- DeFi
- Swap
---
