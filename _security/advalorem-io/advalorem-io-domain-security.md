---
api_specs:
- filename: advalorem-io-capabilities-api-openapi.yml
  format: yaml
  label: Ad Valorem Capabilities API
  slug: advalorem-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-capabilities-api-openapi.yml
- filename: advalorem-io-discovery-api-openapi.yml
  format: yaml
  label: Ad Valorem Discovery API
  slug: advalorem-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-discovery-api-openapi.yml
- filename: advalorem-io-intelligence-api-openapi.yml
  format: yaml
  label: Ad Valorem Intelligence API
  slug: advalorem-io-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-intelligence-api-openapi.yml
- filename: advalorem-io-jobs-api-openapi.yml
  format: yaml
  label: Ad Valorem Jobs API
  slug: advalorem-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-jobs-api-openapi.yml
- filename: advalorem-io-json-rpc-api-openapi.yml
  format: yaml
  label: Ad Valorem JSON RPC API
  slug: advalorem-io-json-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-json-rpc-api-openapi.yml
- filename: advalorem-io-ops-api-openapi.yml
  format: yaml
  label: Ad Valorem Ops API
  slug: advalorem-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-ops-api-openapi.yml
- filename: advalorem-io-outcomes-api-openapi.yml
  format: yaml
  label: Ad Valorem Outcomes API
  slug: advalorem-io-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-outcomes-api-openapi.yml
- filename: advalorem-io-preview-api-openapi.yml
  format: yaml
  label: Ad Valorem Preview API
  slug: advalorem-io-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-preview-api-openapi.yml
- filename: advalorem-io-providers-api-openapi.yml
  format: yaml
  label: Ad Valorem Providers API
  slug: advalorem-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-providers-api-openapi.yml
- filename: advalorem-io-x402-api-openapi.yml
  format: yaml
  label: Ad Valorem X402 API
  slug: advalorem-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: advalorem.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 13:03:48 2027 GMT
  host: advalorem.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ad Valorem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ad Valorem, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ad Valorem
provider_slug: advalorem-io
slug: advalorem-io-domain-security
source_filename: advalorem-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: advalorem.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:03:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: advalorem.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/advalorem-io/security/advalorem-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- MEV
- Ethereum
- x402
- MCP
- AI Agents
- Blockchain
- DeFi
- Liquidations
---
