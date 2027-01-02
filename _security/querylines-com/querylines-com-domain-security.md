---
api_specs:
- filename: querylines-com-carriers-api-openapi.yml
  format: yaml
  label: QueryLines Carriers API
  slug: querylines-com-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-carriers-api-openapi.yml
- filename: querylines-com-cat-api-openapi.yml
  format: yaml
  label: QueryLines Cat API
  slug: querylines-com-cat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-cat-api-openapi.yml
- filename: querylines-com-citizens-api-openapi.yml
  format: yaml
  label: QueryLines Citizens API
  slug: querylines-com-citizens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-citizens-api-openapi.yml
- filename: querylines-com-compare-api-openapi.yml
  format: yaml
  label: QueryLines Compare API
  slug: querylines-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-compare-api-openapi.yml
- filename: querylines-com-coverage-api-openapi.yml
  format: yaml
  label: QueryLines Coverage API
  slug: querylines-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-coverage-api-openapi.yml
- filename: querylines-com-eligibility-api-openapi.yml
  format: yaml
  label: QueryLines Eligibility API
  slug: querylines-com-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-eligibility-api-openapi.yml
- filename: querylines-com-enforcement-api-openapi.yml
  format: yaml
  label: QueryLines Enforcement API
  slug: querylines-com-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-enforcement-api-openapi.yml
- filename: querylines-com-financials-api-openapi.yml
  format: yaml
  label: QueryLines Financials API
  slug: querylines-com-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-financials-api-openapi.yml
- filename: querylines-com-hazard-api-openapi.yml
  format: yaml
  label: QueryLines Hazard API
  slug: querylines-com-hazard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-hazard-api-openapi.yml
- filename: querylines-com-insurers-api-openapi.yml
  format: yaml
  label: QueryLines Insurers API
  slug: querylines-com-insurers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-insurers-api-openapi.yml
- filename: querylines-com-lines-api-openapi.yml
  format: yaml
  label: QueryLines Lines API
  slug: querylines-com-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-lines-api-openapi.yml
- filename: querylines-com-litigation-api-openapi.yml
  format: yaml
  label: QueryLines Litigation API
  slug: querylines-com-litigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-litigation-api-openapi.yml
- filename: querylines-com-premium-api-openapi.yml
  format: yaml
  label: QueryLines Premium API
  slug: querylines-com-premium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-premium-api-openapi.yml
- filename: querylines-com-rates-api-openapi.yml
  format: yaml
  label: QueryLines Rates API
  slug: querylines-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-rates-api-openapi.yml
- filename: querylines-com-solvency-api-openapi.yml
  format: yaml
  label: QueryLines Solvency API
  slug: querylines-com-solvency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-solvency-api-openapi.yml
- filename: querylines-com-syndicates-api-openapi.yml
  format: yaml
  label: QueryLines Syndicates API
  slug: querylines-com-syndicates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-syndicates-api-openapi.yml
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
  domain: querylines.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 20:38:56 2027 GMT
  host: querylines.com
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
- cert_expires: Feb  2 19:49:29 2027 GMT
  host: api.querylines.com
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
name: QueryLines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QueryLines, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: QueryLines
provider_slug: querylines-com
slug: querylines-com-domain-security
source_filename: querylines-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: querylines.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:38:56 2027 GMT\n  hsts: false\n- host: api.querylines.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 19:49:29 2027 GMT\n  hsts: false\ndomains:\n- domain: querylines.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/querylines-com/security/querylines-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Insurance
- Data
- Surplus-lines
- Markets
---
