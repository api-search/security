---
api_specs:
- filename: gasrescue-io-balances-api-openapi.yml
  format: yaml
  label: gasrescue Balances API
  slug: gasrescue-io-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-balances-api-openapi.yml
- filename: gasrescue-io-config-api-openapi.yml
  format: yaml
  label: gasrescue Config API
  slug: gasrescue-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-config-api-openapi.yml
- filename: gasrescue-io-quote-api-openapi.yml
  format: yaml
  label: gasrescue Quote API
  slug: gasrescue-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-quote-api-openapi.yml
- filename: gasrescue-io-swap-quote-api-openapi.yml
  format: yaml
  label: gasrescue Swap Quote API
  slug: gasrescue-io-swap-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-swap-quote-api-openapi.yml
- filename: gasrescue-io-transfers-api-openapi.yml
  format: yaml
  label: gasrescue Transfers API
  slug: gasrescue-io-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-transfers-api-openapi.yml
- filename: gasrescue-io-wallet-check-api-openapi.yml
  format: yaml
  label: gasrescue Wallet Check API
  slug: gasrescue-io-wallet-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-wallet-check-api-openapi.yml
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
  domain: gasrescue.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 09:37:10 2027 GMT
  host: gasrescue.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: gasrescue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for gasrescue, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: gasrescue
provider_slug: gasrescue-io
slug: gasrescue-io-domain-security
source_filename: gasrescue-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gasrescue.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:37:10 2027 GMT\n  hsts: null\ndomains:\n- domain: gasrescue.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gasrescue-io/security/gasrescue-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Stablecoins
- Cryptocurrency
- Payments
- Blockchain
- Gasless Transactions
- MCP
- AI Agents
---
