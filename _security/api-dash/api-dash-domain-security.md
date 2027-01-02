---
api_specs:
- filename: api-dash-api-dash-apis-api-openapi.yml
  format: yaml
  label: API Dash API Dash APIs API
  slug: api-dash-api-dash-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-dash/openapi/api-dash-api-dash-apis-api-openapi.yml
- filename: api-dash-case-conversion-api-openapi.yml
  format: yaml
  label: API Dash Case Conversion API
  slug: api-dash-case-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-dash/openapi/api-dash-case-conversion-api-openapi.yml
- filename: api-dash-country-data-api-openapi.yml
  format: yaml
  label: API Dash Country Data API
  slug: api-dash-country-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-dash/openapi/api-dash-country-data-api-openapi.yml
- filename: api-dash-humanize-api-openapi.yml
  format: yaml
  label: API Dash Humanize API
  slug: api-dash-humanize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-dash/openapi/api-dash-humanize-api-openapi.yml
- filename: api-dash-i-o-api-openapi.yml
  format: yaml
  label: API Dash I/O API
  slug: api-dash-i-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-dash/openapi/api-dash-i-o-api-openapi.yml
- filename: api-dash-sse-api-openapi.yml
  format: yaml
  label: API Dash SSE API
  slug: api-dash-sse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-dash/openapi/api-dash-sse-api-openapi.yml
- filename: api-dash-text-conversion-api-openapi.yml
  format: yaml
  label: API Dash Text Conversion API
  slug: api-dash-text-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-dash/openapi/api-dash-text-conversion-api-openapi.yml
- filename: api-dash-user-authentication-api-openapi.yml
  format: yaml
  label: API Dash User Authentication API
  slug: api-dash-user-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-dash/openapi/api-dash-user-authentication-api-openapi.yml
- filename: api-dash-user-data-api-openapi.yml
  format: yaml
  label: API Dash User Data API
  slug: api-dash-user-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-dash/openapi/api-dash-user-data-api-openapi.yml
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
  domain: apidash.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 04:06:13 2027 GMT
  host: apidash.dev
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 04:06:13 2027 GMT
  host: api.apidash.dev
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: API Dash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API Dash, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: API Dash
provider_slug: api-dash
slug: api-dash-domain-security
source_filename: api-dash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apidash.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:06:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.apidash.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:06:13 2027 GMT\n  hsts: null\ndomains:\n- domain: apidash.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api-dash/security/api-dash-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- API Client
- Open Source
- Flutter
- Desktop
- Mobile
---
