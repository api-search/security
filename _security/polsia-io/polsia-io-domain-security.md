---
api_specs:
- filename: polsia-io-free-agent-tools-api-openapi.yml
  format: yaml
  label: JestSprout Free agent tools API
  slug: polsia-io-free-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polsia-io/openapi/polsia-io-free-agent-tools-api-openapi.yml
- filename: polsia-io-generate-api-openapi.yml
  format: yaml
  label: JestSprout Generate API
  slug: polsia-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polsia-io/openapi/polsia-io-generate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: polsia.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: polsia.io
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: JestSprout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JestSprout, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: JestSprout
provider_slug: polsia-io
slug: polsia-io-domain-security
source_filename: polsia-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polsia.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: polsia.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polsia-io/security/polsia-io-domain-security.yml
summary_line: DMARC
tags:
- Company
- Crypto
- Solana
- Meme Coins
- Rug Check
- MCP
- AI Agents
- x402
- Token Security
---
