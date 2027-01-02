---
api_specs:
- filename: canaryseal-xyz-security-api-openapi.yml
  format: yaml
  label: CanarySeal Security API
  slug: canaryseal-xyz-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canaryseal-xyz/openapi/canaryseal-xyz-security-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: canaryseal.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: canaryseal.xyz
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CanarySeal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CanarySeal, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: CanarySeal
provider_slug: canaryseal-xyz
slug: canaryseal-xyz-domain-security
source_filename: canaryseal-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: canaryseal.xyz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: canaryseal.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canaryseal-xyz/security/canaryseal-xyz-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Security
- AI Agents
- Prompt Injection
- MCP
- x402
- Solana
- Red Teaming
---
