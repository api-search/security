---
api_specs:
- filename: stockdrifts-io-holdings-api-openapi.yml
  format: yaml
  label: StockDrifts Holdings API
  slug: stockdrifts-io-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-holdings-api-openapi.yml
- filename: stockdrifts-io-insiders-jp-api-openapi.yml
  format: yaml
  label: StockDrifts Insiders Jp API
  slug: stockdrifts-io-insiders-jp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-insiders-jp-api-openapi.yml
- filename: stockdrifts-io-insiders-kr-api-openapi.yml
  format: yaml
  label: StockDrifts Insiders Kr API
  slug: stockdrifts-io-insiders-kr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-insiders-kr-api-openapi.yml
- filename: stockdrifts-io-kpi-api-openapi.yml
  format: yaml
  label: StockDrifts Kpi API
  slug: stockdrifts-io-kpi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-kpi-api-openapi.yml
- filename: stockdrifts-io-screen-api-openapi.yml
  format: yaml
  label: StockDrifts Screen API
  slug: stockdrifts-io-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-screen-api-openapi.yml
- filename: stockdrifts-io-transcripts-api-openapi.yml
  format: yaml
  label: StockDrifts Transcripts API
  slug: stockdrifts-io-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-transcripts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stockdrifts.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 15 09:01:20 2027 GMT
  host: stockdrifts.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 22:16:55 2027 GMT
  host: www.stockdrifts.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:00:24 2027 GMT
  host: api2.stockdrifts.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: StockDrifts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StockDrifts, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: StockDrifts
provider_slug: stockdrifts-io
slug: stockdrifts-io-domain-security
source_filename: stockdrifts-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stockdrifts.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 09:01:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.stockdrifts.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 22:16:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api2.stockdrifts.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:00:24 2027 GMT\n  hsts: null\ndomains:\n- domain: stockdrifts.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stockdrifts-io/security/stockdrifts-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Artificial Intelligence
- Stock Research
- Data Platform
- Investor
---
