---
api_specs:
- filename: cables-tools-api-openapi.yml
  format: yaml
  label: Cables Tools API
  slug: cables-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cables/openapi/cables-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cables.live
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: cables.live
  https: false
  https_record:
    present: false
- host: mcp.cables.live
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cables Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cables, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cables
provider_slug: cables
slug: cables-domain-security
source_filename: cables-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cables.live\n  https_record:\n    present: false\n  https: false\n- host: mcp.cables.live\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cables.live\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cables/security/cables-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- MCP Server
- Agent-Native
- x402
- Pay-per-call
- Machine Learning
- Tensorflow JS
- Natural Language Processing
- Computer Vision
- Social Media Analytics
- OpenAPI
- Solana
- Crypto Payments
- Testnet Devnet
---
