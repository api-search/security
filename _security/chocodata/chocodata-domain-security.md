---
api_specs:
- filename: chocodata-amazon-api-openapi.yml
  format: yaml
  label: Chocodata Amazon API
  slug: chocodata-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-amazon-api-openapi.yml
- filename: chocodata-chocodata-api-openapi.yml
  format: yaml
  label: Chocodata Chocodata API
  slug: chocodata-chocodata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-chocodata-api-openapi.yml
- filename: chocodata-reddit-api-openapi.yml
  format: yaml
  label: Chocodata Reddit API
  slug: chocodata-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-reddit-api-openapi.yml
- filename: chocodata-universal-api-openapi.yml
  format: yaml
  label: Chocodata Universal API
  slug: chocodata-universal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-universal-api-openapi.yml
- filename: chocodata-youtube-api-openapi.yml
  format: yaml
  label: Chocodata Youtube API
  slug: chocodata-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-youtube-api-openapi.yml
- filename: chocodata-app-store-api-openapi.yml
  format: yaml
  label: Chocodata App Store API
  slug: chocodata-app-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-app-store-api-openapi.yml
- filename: chocodata-google-play-api-openapi.yml
  format: yaml
  label: Chocodata Google Play API
  slug: chocodata-google-play-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-google-play-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chocodata.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 17:46:34 2027 GMT
  host: chocodata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 14:28:51 2027 GMT
  host: api.chocodata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Chocodata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chocodata, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Chocodata
provider_slug: chocodata
slug: chocodata-domain-security
source_filename: chocodata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chocodata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:46:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.chocodata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 14:28:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chocodata.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/chocodata/security/chocodata-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Web Scraping
- Data Extraction
- SERP
- E-Commerce Data
- Social Media Data
- Proxy
- MCP
- Agent-Native
- Structured Json
---
