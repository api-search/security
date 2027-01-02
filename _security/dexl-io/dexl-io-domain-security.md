---
api_specs:
- filename: dexl-io-agents-api-openapi.yml
  format: yaml
  label: DexL Agents API
  slug: dexl-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexl-io/openapi/dexl-io-agents-api-openapi.yml
- filename: dexl-io-build-tx-api-openapi.yml
  format: yaml
  label: DexL Build Tx API
  slug: dexl-io-build-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexl-io/openapi/dexl-io-build-tx-api-openapi.yml
- filename: dexl-io-tokens-api-openapi.yml
  format: yaml
  label: DexL Tokens API
  slug: dexl-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexl-io/openapi/dexl-io-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dexl.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 14:20:11 2027 GMT
  host: dexl.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DexL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DexL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DexL
provider_slug: dexl-io
slug: dexl-io-domain-security
source_filename: dexl-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dexl.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 14:20:11 2027 GMT\n  hsts: false\ndomains:\n- domain: dexl.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dexl-io/security/dexl-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cryptocurrency
- Blockchain
- Social FI
- Token Launchpad
- DeFi
- x402
- AI Agents
- MCP
---
