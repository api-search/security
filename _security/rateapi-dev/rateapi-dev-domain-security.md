---
api_specs:
- filename: rateapi-dev-admin-api-openapi.yml
  format: yaml
  label: RateAPI Admin API
  slug: rateapi-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-admin-api-openapi.yml
- filename: rateapi-dev-api-key-management-api-openapi.yml
  format: yaml
  label: RateAPI API Key Management API
  slug: rateapi-dev-api-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-api-key-management-api-openapi.yml
- filename: rateapi-dev-data-analytics-api-openapi.yml
  format: yaml
  label: RateAPI Data & Analytics API
  slug: rateapi-dev-data-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-data-analytics-api-openapi.yml
- filename: rateapi-dev-decision-monitors-api-openapi.yml
  format: yaml
  label: RateAPI Decision Monitors API
  slug: rateapi-dev-decision-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-decision-monitors-api-openapi.yml
- filename: rateapi-dev-metadata-api-openapi.yml
  format: yaml
  label: RateAPI Metadata API
  slug: rateapi-dev-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-metadata-api-openapi.yml
- filename: rateapi-dev-monitors-api-openapi.yml
  format: yaml
  label: RateAPI Monitors API
  slug: rateapi-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-monitors-api-openapi.yml
- filename: rateapi-dev-primary-decisions-api-openapi.yml
  format: yaml
  label: RateAPI Primary - Decisions API
  slug: rateapi-dev-primary-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-primary-decisions-api-openapi.yml
- filename: rateapi-dev-rates-api-openapi.yml
  format: yaml
  label: RateAPI Rates API
  slug: rateapi-dev-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-rates-api-openapi.yml
- filename: rateapi-dev-reference-data-api-openapi.yml
  format: yaml
  label: RateAPI Reference Data API
  slug: rateapi-dev-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateapi-dev/openapi/rateapi-dev-reference-data-api-openapi.yml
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
  domain: rateapi.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 05:47:39 2027 GMT
  host: rateapi.dev
  hsts: false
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
- cert_expires: Feb  1 03:06:58 2027 GMT
  host: api.rateapi.dev
  hsts: false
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
name: RateAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RateAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RateAPI
provider_slug: rateapi-dev
slug: rateapi-dev-domain-security
source_filename: rateapi-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rateapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 05:47:39 2027 GMT\n  hsts: false\n- host: api.rateapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:06:58 2027 GMT\n  hsts: false\ndomains:\n- domain: rateapi.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rateapi-dev/security/rateapi-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Lending
- Deposits
- Credit Union
- Rate Data
---
