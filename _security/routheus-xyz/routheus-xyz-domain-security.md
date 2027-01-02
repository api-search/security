---
api_specs:
- filename: routheus-xyz-router-api-openapi.yml
  format: yaml
  label: routheus-xyz Router API
  slug: routheus-xyz-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routheus-xyz/openapi/routheus-xyz-router-api-openapi.yml
- filename: routheus-xyz-tokens-api-openapi.yml
  format: yaml
  label: routheus-xyz Tokens API
  slug: routheus-xyz-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routheus-xyz/openapi/routheus-xyz-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: routheus.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: routheus.xyz
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: routheus-xyz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for routheus-xyz, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: routheus-xyz
provider_slug: routheus-xyz
slug: routheus-xyz-domain-security
source_filename: routheus-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: routheus.xyz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: routheus.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/routheus-xyz/security/routheus-xyz-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- DeFi
- Cryptocurrency
- Decentralized Exchange
- Multi-Chain
- Swap
---
