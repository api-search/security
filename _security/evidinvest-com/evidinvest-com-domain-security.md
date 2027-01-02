---
api_specs:
- filename: evidinvest-com-calculations-api-openapi.yml
  format: yaml
  label: evidinvest-com Calculations API
  slug: evidinvest-com-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidinvest-com/openapi/evidinvest-com-calculations-api-openapi.yml
- filename: evidinvest-com-financial-data-api-openapi.yml
  format: yaml
  label: evidinvest-com Financial Data API
  slug: evidinvest-com-financial-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidinvest-com/openapi/evidinvest-com-financial-data-api-openapi.yml
- filename: evidinvest-com-machine-payments-api-openapi.yml
  format: yaml
  label: evidinvest-com Machine Payments API
  slug: evidinvest-com-machine-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidinvest-com/openapi/evidinvest-com-machine-payments-api-openapi.yml
- filename: evidinvest-com-market-data-api-openapi.yml
  format: yaml
  label: evidinvest-com Market Data API
  slug: evidinvest-com-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidinvest-com/openapi/evidinvest-com-market-data-api-openapi.yml
- filename: evidinvest-com-portfolio-api-openapi.yml
  format: yaml
  label: evidinvest-com Portfolio API
  slug: evidinvest-com-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidinvest-com/openapi/evidinvest-com-portfolio-api-openapi.yml
- filename: evidinvest-com-sec-filings-api-openapi.yml
  format: yaml
  label: evidinvest-com SEC Filings API
  slug: evidinvest-com-sec-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidinvest-com/openapi/evidinvest-com-sec-filings-api-openapi.yml
- filename: evidinvest-com-user-lists-api-openapi.yml
  format: yaml
  label: evidinvest-com User Lists API
  slug: evidinvest-com-user-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidinvest-com/openapi/evidinvest-com-user-lists-api-openapi.yml
- filename: evidinvest-com-valuation-api-openapi.yml
  format: yaml
  label: evidinvest-com Valuation API
  slug: evidinvest-com-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidinvest-com/openapi/evidinvest-com-valuation-api-openapi.yml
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
  domain: evidinvest.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Jan 21 14:55:35 2027 GMT
  host: evidinvest.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: mcp.evidinvest.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: evidinvest-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for evidinvest-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: evidinvest-com
provider_slug: evidinvest-com
slug: evidinvest-com-domain-security
source_filename: evidinvest-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evidinvest.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 14:55:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.evidinvest.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: evidinvest.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evidinvest-com/security/evidinvest-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Valuation
- Data
---
