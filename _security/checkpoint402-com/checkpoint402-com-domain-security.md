---
api_specs:
- filename: checkpoint402-com-blockchain-api-openapi.yml
  format: yaml
  label: Checkpoint402 Blockchain API
  slug: checkpoint402-com-blockchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-blockchain-api-openapi.yml
- filename: checkpoint402-com-defi-api-openapi.yml
  format: yaml
  label: Checkpoint402 Defi API
  slug: checkpoint402-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-defi-api-openapi.yml
- filename: checkpoint402-com-sanctions-api-openapi.yml
  format: yaml
  label: Checkpoint402 Sanctions API
  slug: checkpoint402-com-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-sanctions-api-openapi.yml
- filename: checkpoint402-com-sec-api-openapi.yml
  format: yaml
  label: Checkpoint402 Sec API
  slug: checkpoint402-com-sec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-sec-api-openapi.yml
- filename: checkpoint402-com-tokens-api-openapi.yml
  format: yaml
  label: Checkpoint402 Tokens API
  slug: checkpoint402-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: checkpoint402.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 14 16:39:07 2027 GMT
  host: checkpoint402.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 03:29:01 2027 GMT
  host: api.checkpoint402.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Checkpoint402 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Checkpoint402, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Checkpoint402
provider_slug: checkpoint402-com
slug: checkpoint402-com-domain-security
source_filename: checkpoint402-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: checkpoint402.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:39:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.checkpoint402.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:29:01 2027 GMT\n  hsts: false\ndomains:\n- domain: checkpoint402.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/checkpoint402-com/security/checkpoint402-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- x402
- Payments
- Cryptocurrency
- DeFi
- Blockchain
- Sanctions Screening
- SEC Filings
- MCP
---
