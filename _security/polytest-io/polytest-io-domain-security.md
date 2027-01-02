---
api_specs:
- filename: polytest-io-account-api-openapi.yml
  format: yaml
  label: PolyTest Account API
  slug: polytest-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-account-api-openapi.yml
- filename: polytest-io-health-api-openapi.yml
  format: yaml
  label: PolyTest Health API
  slug: polytest-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-health-api-openapi.yml
- filename: polytest-io-markets-api-openapi.yml
  format: yaml
  label: PolyTest Markets API
  slug: polytest-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-markets-api-openapi.yml
- filename: polytest-io-snapshots-api-openapi.yml
  format: yaml
  label: PolyTest Snapshots API
  slug: polytest-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-snapshots-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: polytest.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 09:59:02 2027 GMT
  host: polytest.io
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
name: PolyTest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PolyTest, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PolyTest
provider_slug: polytest-io
slug: polytest-io-domain-security
source_filename: polytest-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polytest.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:59:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: polytest.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polytest-io/security/polytest-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Prediction Markets
- Polymarket
- Backtesting
- Market Data
- Trading
- Cryptocurrency
- Historical Data
- MCP
---
