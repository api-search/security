---
api_specs:
- filename: pipwire-io-accounts-api-openapi.yml
  format: yaml
  label: Pipwire Accounts API
  slug: pipwire-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-accounts-api-openapi.yml
- filename: pipwire-io-health-api-openapi.yml
  format: yaml
  label: Pipwire Health API
  slug: pipwire-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-health-api-openapi.yml
- filename: pipwire-io-market-api-openapi.yml
  format: yaml
  label: Pipwire Market API
  slug: pipwire-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-market-api-openapi.yml
- filename: pipwire-io-status-api-openapi.yml
  format: yaml
  label: Pipwire Status API
  slug: pipwire-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-status-api-openapi.yml
- filename: pipwire-io-trading-api-openapi.yml
  format: yaml
  label: Pipwire Trading API
  slug: pipwire-io-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-trading-api-openapi.yml
- filename: pipwire-io-usage-api-openapi.yml
  format: yaml
  label: Pipwire Usage API
  slug: pipwire-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pipwire.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 16:02:27 2027 GMT
  host: pipwire.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pipwire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pipwire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pipwire
provider_slug: pipwire-io
slug: pipwire-io-domain-security
source_filename: pipwire-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipwire.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:02:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pipwire.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipwire-io/security/pipwire-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trading
- MetaTrader 5
- Foreign Exchange
- Brokerage
- MCP
- WebSocket
- Fintech
---
