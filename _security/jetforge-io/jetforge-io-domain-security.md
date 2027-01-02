---
api_specs:
- filename: jetforge-io-health-api-openapi.yml
  format: yaml
  label: JetForge Health API
  slug: jetforge-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-health-api-openapi.yml
- filename: jetforge-io-markets-api-openapi.yml
  format: yaml
  label: JetForge Markets API
  slug: jetforge-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-markets-api-openapi.yml
- filename: jetforge-io-quote-api-openapi.yml
  format: yaml
  label: JetForge Quote API
  slug: jetforge-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-quote-api-openapi.yml
- filename: jetforge-io-trade-api-openapi.yml
  format: yaml
  label: JetForge Trade API
  slug: jetforge-io-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-trade-api-openapi.yml
- filename: jetforge-io-wallet-api-openapi.yml
  format: yaml
  label: JetForge Wallet API
  slug: jetforge-io-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jetforge.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 21:49:59 2027 GMT
  host: jetforge.io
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
name: JetForge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JetForge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: JetForge
provider_slug: jetforge-io
slug: jetforge-io-domain-security
source_filename: jetforge-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jetforge.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:49:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jetforge.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jetforge-io/security/jetforge-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Solana
- Blockchain
- Cryptocurrency
- Token Launchpad
- Decentralized Finance
- Market Data
- Trading
- MCP
---
