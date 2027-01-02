---
api_specs:
- filename: finance-foundation-all-api-openapi.yml
  format: yaml
  label: finance-foundation All API
  slug: finance-foundation-all-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-all-api-openapi.yml
- filename: finance-foundation-assets-api-openapi.yml
  format: yaml
  label: finance-foundation Assets API
  slug: finance-foundation-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-assets-api-openapi.yml
- filename: finance-foundation-banks-api-openapi.yml
  format: yaml
  label: finance-foundation Banks API
  slug: finance-foundation-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-banks-api-openapi.yml
- filename: finance-foundation-clearing-api-openapi.yml
  format: yaml
  label: finance-foundation Clearing API
  slug: finance-foundation-clearing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-clearing-api-openapi.yml
- filename: finance-foundation-companies-api-openapi.yml
  format: yaml
  label: finance-foundation Companies API
  slug: finance-foundation-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-companies-api-openapi.yml
- filename: finance-foundation-countries-api-openapi.yml
  format: yaml
  label: finance-foundation Countries API
  slug: finance-foundation-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-countries-api-openapi.yml
- filename: finance-foundation-finance-foundation-api-api-openapi.yml
  format: yaml
  label: finance-foundation Finance Foundation API
  slug: finance-foundation-finance-foundation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-finance-foundation-api-api-openapi.yml
- filename: finance-foundation-funds-api-openapi.yml
  format: yaml
  label: finance-foundation Funds API
  slug: finance-foundation-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-funds-api-openapi.yml
- filename: finance-foundation-graph-api-openapi.yml
  format: yaml
  label: finance-foundation Graph API
  slug: finance-foundation-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-graph-api-openapi.yml
- filename: finance-foundation-indicators-api-openapi.yml
  format: yaml
  label: finance-foundation Indicators API
  slug: finance-foundation-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-indicators-api-openapi.yml
- filename: finance-foundation-ingest-api-openapi.yml
  format: yaml
  label: finance-foundation Ingest API
  slug: finance-foundation-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-ingest-api-openapi.yml
- filename: finance-foundation-live-api-openapi.yml
  format: yaml
  label: finance-foundation Live API
  slug: finance-foundation-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-live-api-openapi.yml
- filename: finance-foundation-markets-api-openapi.yml
  format: yaml
  label: finance-foundation Markets API
  slug: finance-foundation-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-markets-api-openapi.yml
- filename: finance-foundation-research-api-openapi.yml
  format: yaml
  label: finance-foundation Research API
  slug: finance-foundation-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-research-api-openapi.yml
- filename: finance-foundation-resolve-api-openapi.yml
  format: yaml
  label: finance-foundation Resolve API
  slug: finance-foundation-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-resolve-api-openapi.yml
- filename: finance-foundation-schema-api-openapi.yml
  format: yaml
  label: finance-foundation Schema API
  slug: finance-foundation-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-schema-api-openapi.yml
- filename: finance-foundation-search-api-openapi.yml
  format: yaml
  label: finance-foundation Search API
  slug: finance-foundation-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finance-foundation/openapi/finance-foundation-search-api-openapi.yml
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
  domain: finance.foundation
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 18:16:14 2027 GMT
  host: finance.foundation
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: finance-foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for finance-foundation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: finance-foundation
provider_slug: finance-foundation
slug: finance-foundation-domain-security
source_filename: finance-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finance.foundation\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 18:16:14 2027 GMT\n  hsts: false\ndomains:\n- domain: finance.foundation\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finance-foundation/security/finance-foundation-domain-security.yml
summary_line: TLSv1.3
tags:
- Finance
- Data
- Open Data
- Artificial Intelligence
---
