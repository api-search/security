---
api_specs:
- filename: un-comtrade-bulk-download-api-openapi.yml
  format: yaml
  label: UN Comtrade Bulk Download API
  slug: un-comtrade-bulk-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/un-comtrade/openapi/un-comtrade-bulk-download-api-openapi.yml
- filename: un-comtrade-data-availability-api-openapi.yml
  format: yaml
  label: UN Comtrade Data Availability API
  slug: un-comtrade-data-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/un-comtrade/openapi/un-comtrade-data-availability-api-openapi.yml
- filename: un-comtrade-final-trade-data-api-openapi.yml
  format: yaml
  label: UN Comtrade Final Trade Data API
  slug: un-comtrade-final-trade-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/un-comtrade/openapi/un-comtrade-final-trade-data-api-openapi.yml
- filename: un-comtrade-public-preview-api-openapi.yml
  format: yaml
  label: UN Comtrade Public Preview API
  slug: un-comtrade-public-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/un-comtrade/openapi/un-comtrade-public-preview-api-openapi.yml
- filename: un-comtrade-reference-data-api-openapi.yml
  format: yaml
  label: UN Comtrade Reference Data API
  slug: un-comtrade-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/un-comtrade/openapi/un-comtrade-reference-data-api-openapi.yml
- filename: un-comtrade-tariffline-data-api-openapi.yml
  format: yaml
  label: UN Comtrade Tariffline Data API
  slug: un-comtrade-tariffline-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/un-comtrade/openapi/un-comtrade-tariffline-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: un.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Feb  5 14:16:37 2027 GMT
  host: comtrade.un.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 18:41:24 2027 GMT
  host: comtradedeveloper.un.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 30 23:59:59 2027 GMT
  host: comtradeapi.un.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UN Comtrade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UN Comtrade, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UN Comtrade
provider_slug: un-comtrade
slug: un-comtrade-domain-security
source_filename: un-comtrade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: comtrade.un.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 14:16:37 2027 GMT\n  hsts: null\n- host: comtradedeveloper.un.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:41:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: comtradeapi.un.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: un.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/un-comtrade/security/un-comtrade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Trade
- International Trade
- Import
- Export
- Statistics
- United Nations
- Economics
- Commodities
- Bilateral Trade
- HS Codes
- SITC
---
