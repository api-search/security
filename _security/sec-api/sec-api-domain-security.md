---
api_specs:
- filename: sec-api-asyncapi.yml
  format: yaml
  label: SEC API Filing Stream API
  slug: sec-api-filing-stream-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/sec-api/asyncapi/sec-api-asyncapi.yml
- filename: sec-api-extractor-api-openapi.yml
  format: yaml
  label: SEC API Extractor API
  slug: sec-api-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec-api/openapi/sec-api-extractor-api-openapi.yml
- filename: sec-api-filing-query-api-openapi.yml
  format: yaml
  label: SEC API Filing Query API
  slug: sec-api-filing-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec-api/openapi/sec-api-filing-query-api-openapi.yml
- filename: sec-api-form-13f-api-openapi.yml
  format: yaml
  label: SEC API Form 13F API
  slug: sec-api-form-13f-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec-api/openapi/sec-api-form-13f-api-openapi.yml
- filename: sec-api-full-text-search-api-openapi.yml
  format: yaml
  label: SEC API Full-Text Search API
  slug: sec-api-full-text-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec-api/openapi/sec-api-full-text-search-api-openapi.yml
- filename: sec-api-insider-trading-api-openapi.yml
  format: yaml
  label: SEC API Insider Trading API
  slug: sec-api-insider-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec-api/openapi/sec-api-insider-trading-api-openapi.yml
- filename: sec-api-xbrl-api-openapi.yml
  format: yaml
  label: SEC API XBRL API
  slug: sec-api-xbrl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec-api/openapi/sec-api-xbrl-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sec-api.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: sec-api.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: stream.sec-api.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: api.sec-api.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SEC API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEC API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SEC API
provider_slug: sec-api
slug: sec-api-domain-security
source_filename: sec-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sec-api.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: false\n- host: stream.sec-api.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: false\n- host: api.sec-api.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: sec-api.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sec-api/security/sec-api-domain-security.yml
summary_line: TLSv1.3
tags:
- SEC Filings
- Regulatory Filings
- EDGAR
- Financial Data
- Compliance
- Government Reports
- Insider Trading
- 13F
- XBRL
- Full-Text Search
- Real-Time
---
