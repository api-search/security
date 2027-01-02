---
api_specs:
- filename: fundspecdata-io-account-api-openapi.yml
  format: yaml
  label: FundSpec Data Account API
  slug: fundspecdata-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-account-api-openapi.yml
- filename: fundspecdata-io-billing-api-openapi.yml
  format: yaml
  label: FundSpec Data Billing API
  slug: fundspecdata-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-billing-api-openapi.yml
- filename: fundspecdata-io-bulk-api-openapi.yml
  format: yaml
  label: FundSpec Data Bulk API
  slug: fundspecdata-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-bulk-api-openapi.yml
- filename: fundspecdata-io-contact-api-openapi.yml
  format: yaml
  label: FundSpec Data Contact API
  slug: fundspecdata-io-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-contact-api-openapi.yml
- filename: fundspecdata-io-explore-api-openapi.yml
  format: yaml
  label: FundSpec Data Explore API
  slug: fundspecdata-io-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-explore-api-openapi.yml
- filename: fundspecdata-io-fair-value-api-openapi.yml
  format: yaml
  label: FundSpec Data Fair Value API
  slug: fundspecdata-io-fair-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-fair-value-api-openapi.yml
- filename: fundspecdata-io-fundamentals-api-openapi.yml
  format: yaml
  label: FundSpec Data Fundamentals API
  slug: fundspecdata-io-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-fundamentals-api-openapi.yml
- filename: fundspecdata-io-keys-api-openapi.yml
  format: yaml
  label: FundSpec Data Keys API
  slug: fundspecdata-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-keys-api-openapi.yml
- filename: fundspecdata-io-metrics-api-openapi.yml
  format: yaml
  label: FundSpec Data Metrics API
  slug: fundspecdata-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-metrics-api-openapi.yml
- filename: fundspecdata-io-momentum-api-openapi.yml
  format: yaml
  label: FundSpec Data Momentum API
  slug: fundspecdata-io-momentum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-momentum-api-openapi.yml
- filename: fundspecdata-io-relative-value-api-openapi.yml
  format: yaml
  label: FundSpec Data Relative Value API
  slug: fundspecdata-io-relative-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-relative-value-api-openapi.yml
- filename: fundspecdata-io-status-api-openapi.yml
  format: yaml
  label: FundSpec Data Status API
  slug: fundspecdata-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-status-api-openapi.yml
- filename: fundspecdata-io-technicals-api-openapi.yml
  format: yaml
  label: FundSpec Data Technicals API
  slug: fundspecdata-io-technicals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-technicals-api-openapi.yml
- filename: fundspecdata-io-tickers-api-openapi.yml
  format: yaml
  label: FundSpec Data Tickers API
  slug: fundspecdata-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-tickers-api-openapi.yml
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
  domain: fundspecdata.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 22:00:15 2027 GMT
  host: fundspecdata.io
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
name: FundSpec Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FundSpec Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FundSpec Data
provider_slug: fundspecdata-io
slug: fundspecdata-io-domain-security
source_filename: fundspecdata-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fundspecdata.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:00:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fundspecdata.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fundspecdata-io/security/fundspecdata-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Data
- Market Data
- Stocks
- Fundamentals
- Valuation
- SEC Filings
- MCP
- Fintech
---
