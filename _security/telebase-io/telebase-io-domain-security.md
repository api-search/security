---
api_specs:
- filename: telebase-io-openapi.yml
  format: yaml
  label: SIM Swap API
  slug: sim-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telebase-io/openapi/telebase-io-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: telebase.io
  spf: true
hosts:
- cert_expires: Jan 20 03:33:50 2027 GMT
  host: telebase.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 20:57:19 2027 GMT
  host: app.telebase.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Telebase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Telebase, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Telebase
provider_slug: telebase-io
slug: telebase-io-domain-security
source_filename: telebase-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: telebase.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 03:33:50 2027 GMT\n  hsts: false\n- host: app.telebase.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 20:57:19 2027 GMT\n  hsts: false\ndomains:\n- domain: telebase.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/telebase-io/security/telebase-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SIM Swap
- Fraud Prevention
- Identity Verification
- KYC
- Neobanks
- Crypto Exchanges
---
