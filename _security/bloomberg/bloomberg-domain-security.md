---
api_specs:
- filename: bloomberg-field-discovery-api-openapi.yml
  format: yaml
  label: Bloomberg Field Discovery API
  slug: bloomberg-field-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg/openapi/bloomberg-field-discovery-api-openapi.yml
- filename: bloomberg-historical-data-api-openapi.yml
  format: yaml
  label: Bloomberg Historical Data API
  slug: bloomberg-historical-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg/openapi/bloomberg-historical-data-api-openapi.yml
- filename: bloomberg-intraday-bars-api-openapi.yml
  format: yaml
  label: Bloomberg Intraday Bars API
  slug: bloomberg-intraday-bars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg/openapi/bloomberg-intraday-bars-api-openapi.yml
- filename: bloomberg-intraday-ticks-api-openapi.yml
  format: yaml
  label: Bloomberg Intraday Ticks API
  slug: bloomberg-intraday-ticks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg/openapi/bloomberg-intraday-ticks-api-openapi.yml
- filename: bloomberg-real-time-bars-api-openapi.yml
  format: yaml
  label: Bloomberg Real-Time Bars API
  slug: bloomberg-real-time-bars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg/openapi/bloomberg-real-time-bars-api-openapi.yml
- filename: bloomberg-real-time-market-data-api-openapi.yml
  format: yaml
  label: Bloomberg Real-Time Market Data API
  slug: bloomberg-real-time-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg/openapi/bloomberg-real-time-market-data-api-openapi.yml
- filename: bloomberg-reference-data-api-openapi.yml
  format: yaml
  label: Bloomberg Reference Data API
  slug: bloomberg-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg/openapi/bloomberg-reference-data-api-openapi.yml
- filename: bloomberg-vwap-api-openapi.yml
  format: yaml
  label: Bloomberg VWAP API
  slug: bloomberg-vwap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg/openapi/bloomberg-vwap-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:reportvuln@bloomberg.net"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: bloomberg.com
  spf: true
hosts:
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: bloomberg.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: developer.bloomberg.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: www.bloomberg.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bloomberg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bloomberg, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bloomberg
provider_slug: bloomberg
slug: bloomberg-domain-security
source_filename: bloomberg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bloomberg.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: null\n- host: developer.bloomberg.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.bloomberg.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bloomberg.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:reportvuln@bloomberg.net\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bloomberg/security/bloomberg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Business Intelligence
- Data License
- Enterprise
- Execution Management
- Financial Services
- Market Data
- News
- Quantitative Analysis
- Trading
- Transaction Cost Analysis
- Financial Data
- Terminal
- BQL
- Query Language
- Data Query
- Bloomberg
---
