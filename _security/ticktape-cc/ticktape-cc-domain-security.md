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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ticktape.cc
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: ticktape.cc
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TickTape Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TickTape, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TickTape
provider_slug: ticktape-cc
slug: ticktape-cc-domain-security
source_filename: ticktape-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ticktape.cc\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ticktape.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ticktape-cc/security/ticktape-cc-domain-security.yml
summary_line: DMARC
tags:
- Preflight
- Agents
- Polymarket
- USDC
- trading safety
- Cryptocurrency
---
