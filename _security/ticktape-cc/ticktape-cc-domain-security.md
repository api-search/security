---
api_specs:
- filename: ticktape-cc-payment-api-openapi.yml
  format: yaml
  label: TickTape Payment API
  slug: ticktape-cc-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticktape-cc/openapi/ticktape-cc-payment-api-openapi.yml
- filename: ticktape-cc-preflight-api-openapi.yml
  format: yaml
  label: TickTape Preflight API
  slug: ticktape-cc-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticktape-cc/openapi/ticktape-cc-preflight-api-openapi.yml
- filename: ticktape-cc-wallets-api-openapi.yml
  format: yaml
  label: TickTape Wallets API
  slug: ticktape-cc-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticktape-cc/openapi/ticktape-cc-wallets-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: ticktape.cc
  spf: true
hosts:
- cert_expires: Feb  5 22:43:58 2027 GMT
  host: ticktape.cc
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TickTape Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TickTape, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TickTape
provider_slug: ticktape-cc
slug: ticktape-cc-domain-security
source_filename: ticktape-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ticktape.cc\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 22:43:58 2027 GMT\n  hsts: false\ndomains:\n- domain: ticktape.cc\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ticktape-cc/security/ticktape-cc-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Preflight
- Agents
- Polymarket
- USDC
- trading safety
- Cryptocurrency
---
