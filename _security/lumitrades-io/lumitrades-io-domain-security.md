---
api_specs:
- filename: lumitrades-io-badge-api-openapi.yml
  format: yaml
  label: Lumi Trades Badge API
  slug: lumitrades-io-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-badge-api-openapi.yml
- filename: lumitrades-io-health-api-openapi.yml
  format: yaml
  label: Lumi Trades Health API
  slug: lumitrades-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-health-api-openapi.yml
- filename: lumitrades-io-samples-api-openapi.yml
  format: yaml
  label: Lumi Trades Samples API
  slug: lumitrades-io-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-samples-api-openapi.yml
- filename: lumitrades-io-seller-monitoring-api-openapi.yml
  format: yaml
  label: Lumi Trades Seller Monitoring API
  slug: lumitrades-io-seller-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-seller-monitoring-api-openapi.yml
- filename: lumitrades-io-trust-api-openapi.yml
  format: yaml
  label: Lumi Trades Trust API
  slug: lumitrades-io-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-trust-api-openapi.yml
- filename: lumitrades-io-trust-feed-api-openapi.yml
  format: yaml
  label: Lumi Trades Trust Feed API
  slug: lumitrades-io-trust-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-trust-feed-api-openapi.yml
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
  domain: lumitrades.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 20 22:43:47 2027 GMT
  host: lumitrades.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lumi Trades Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumi Trades, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lumi Trades
provider_slug: lumitrades-io
slug: lumitrades-io-domain-security
source_filename: lumitrades-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lumitrades.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 22:43:47 2027 GMT\n  hsts: false\ndomains:\n- domain: lumitrades.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumitrades-io/security/lumitrades-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- x402
- AI Agents
- Agentic Payments
- Trust and Safety
- Vendor Verification
- Stablecoins
- XRP Ledger
- Base
- Stellar
- MCP
---
