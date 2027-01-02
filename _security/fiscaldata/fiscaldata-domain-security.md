---
api_specs:
- filename: fiscaldata-daily-treasury-statement-api-openapi.yml
  format: yaml
  label: U.S. Treasury Fiscal Data Daily Treasury Statement API
  slug: fiscaldata-daily-treasury-statement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiscaldata/openapi/fiscaldata-daily-treasury-statement-api-openapi.yml
- filename: fiscaldata-debt-api-openapi.yml
  format: yaml
  label: U.S. Treasury Fiscal Data Debt API
  slug: fiscaldata-debt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiscaldata/openapi/fiscaldata-debt-api-openapi.yml
- filename: fiscaldata-exchange-rates-api-openapi.yml
  format: yaml
  label: U.S. Treasury Fiscal Data Exchange Rates API
  slug: fiscaldata-exchange-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiscaldata/openapi/fiscaldata-exchange-rates-api-openapi.yml
- filename: fiscaldata-interest-rates-api-openapi.yml
  format: yaml
  label: U.S. Treasury Fiscal Data Interest Rates API
  slug: fiscaldata-interest-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiscaldata/openapi/fiscaldata-interest-rates-api-openapi.yml
- filename: fiscaldata-monthly-treasury-statement-api-openapi.yml
  format: yaml
  label: U.S. Treasury Fiscal Data Monthly Treasury Statement API
  slug: fiscaldata-monthly-treasury-statement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiscaldata/openapi/fiscaldata-monthly-treasury-statement-api-openapi.yml
- filename: fiscaldata-securities-api-openapi.yml
  format: yaml
  label: U.S. Treasury Fiscal Data Securities API
  slug: fiscaldata-securities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiscaldata/openapi/fiscaldata-securities-api-openapi.yml
- filename: fiscaldata-national-debt-api-openapi.yml
  format: yaml
  label: U.S. Treasury Fiscal Data National Debt API
  slug: fiscaldata-national-debt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiscaldata/openapi/fiscaldata-national-debt-api-openapi.yml
- filename: fiscaldata-treasury-statements-api-openapi.yml
  format: yaml
  label: U.S. Treasury Fiscal Data Treasury Statements API
  slug: fiscaldata-treasury-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiscaldata/openapi/fiscaldata-treasury-statements-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: treasury.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
  - openai
hosts:
- cert_expires: Feb 12 17:00:43 2027 GMT
  host: fiscaldata.treasury.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 17:00:43 2027 GMT
  host: api.fiscaldata.treasury.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: U.S. Treasury Fiscal Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for U.S. Treasury Fiscal Data, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: U.S. Treasury Fiscal Data
provider_slug: fiscaldata
slug: fiscaldata-domain-security
source_filename: fiscaldata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fiscaldata.treasury.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:00:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fiscaldata.treasury.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:00:43 2027 GMT\n  hsts: null\ndomains:\n- domain: treasury.gov\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - apple\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fiscaldata/security/fiscaldata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government Data
- Treasury
- Economic Indicators
- Interest Rates
- Open Data
- National Debt
- Government Reports
- Public Domain
- Federal Finance
- Finance
- Public APIs
---
