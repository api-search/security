---
api_specs:
- filename: dunkapi-com-basic-lookup-api-openapi.yml
  format: yaml
  label: dunkapi-com Basic lookup API
  slug: dunkapi-com-basic-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-basic-lookup-api-openapi.yml
- filename: dunkapi-com-multi-table-api-openapi.yml
  format: yaml
  label: dunkapi-com Multi Table API
  slug: dunkapi-com-multi-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-multi-table-api-openapi.yml
- filename: dunkapi-com-static-reference-api-openapi.yml
  format: yaml
  label: dunkapi-com Static reference API
  slug: dunkapi-com-static-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-static-reference-api-openapi.yml
- filename: dunkapi-com-stats-aggregation-api-openapi.yml
  format: yaml
  label: dunkapi-com Stats + aggregation API
  slug: dunkapi-com-stats-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-stats-aggregation-api-openapi.yml
- filename: dunkapi-com-time-series-api-openapi.yml
  format: yaml
  label: dunkapi-com Time Series API
  slug: dunkapi-com-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-time-series-api-openapi.yml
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
  domain: dunkapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 13:44:11 2027 GMT
  host: dunkapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 13:39:17 2027 GMT
  host: mcp.dunkapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: dunkapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dunkapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: dunkapi-com
provider_slug: dunkapi-com
slug: dunkapi-com-domain-security
source_filename: dunkapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dunkapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 13:44:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.dunkapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:39:17 2027 GMT\n  hsts: null\ndomains:\n- domain: dunkapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dunkapi-com/security/dunkapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Basketball
- NBA
- Data
---
