---
api_specs:
- filename: annalist-io-atlas-api-openapi.yml
  format: yaml
  label: Annalist Atlas API
  slug: annalist-io-atlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-atlas-api-openapi.yml
- filename: annalist-io-atlas-json-api-openapi.yml
  format: yaml
  label: Annalist Atlas.json API
  slug: annalist-io-atlas-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-atlas-json-api-openapi.yml
- filename: annalist-io-atlas-matrices-json-api-openapi.yml
  format: yaml
  label: Annalist Atlas Matrices.json API
  slug: annalist-io-atlas-matrices-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-atlas-matrices-json-api-openapi.yml
- filename: annalist-io-benchmarks-json-api-openapi.yml
  format: yaml
  label: Annalist Benchmarks.json API
  slug: annalist-io-benchmarks-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-benchmarks-json-api-openapi.yml
- filename: annalist-io-changes-json-api-openapi.yml
  format: yaml
  label: Annalist Changes.json API
  slug: annalist-io-changes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-changes-json-api-openapi.yml
- filename: annalist-io-companies-api-openapi.yml
  format: yaml
  label: Annalist Companies API
  slug: annalist-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-companies-api-openapi.yml
- filename: annalist-io-companies-json-api-openapi.yml
  format: yaml
  label: Annalist Companies.json API
  slug: annalist-io-companies-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-companies-json-api-openapi.yml
- filename: annalist-io-deal-lab-api-openapi.yml
  format: yaml
  label: Annalist Deal Lab API
  slug: annalist-io-deal-lab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-deal-lab-api-openapi.yml
- filename: annalist-io-loan-book-api-openapi.yml
  format: yaml
  label: Annalist Loan Book API
  slug: annalist-io-loan-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-loan-book-api-openapi.yml
- filename: annalist-io-loan-book-json-api-openapi.yml
  format: yaml
  label: Annalist Loan Book.json API
  slug: annalist-io-loan-book-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-loan-book-json-api-openapi.yml
- filename: annalist-io-overview-json-api-openapi.yml
  format: yaml
  label: Annalist Overview.json API
  slug: annalist-io-overview-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-overview-json-api-openapi.yml
- filename: annalist-io-ownership-json-api-openapi.yml
  format: yaml
  label: Annalist Ownership.json API
  slug: annalist-io-ownership-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-ownership-json-api-openapi.yml
- filename: annalist-io-panel-api-openapi.yml
  format: yaml
  label: Annalist Panel API
  slug: annalist-io-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-panel-api-openapi.yml
- filename: annalist-io-quality-json-api-openapi.yml
  format: yaml
  label: Annalist Quality.json API
  slug: annalist-io-quality-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-quality-json-api-openapi.yml
- filename: annalist-io-screener-banks-json-api-openapi.yml
  format: yaml
  label: Annalist Screener Banks.json API
  slug: annalist-io-screener-banks-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-screener-banks-json-api-openapi.yml
- filename: annalist-io-screener-json-api-openapi.yml
  format: yaml
  label: Annalist Screener.json API
  slug: annalist-io-screener-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-screener-json-api-openapi.yml
- filename: annalist-io-search-api-openapi.yml
  format: yaml
  label: Annalist Search API
  slug: annalist-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/annalist-io/openapi/annalist-io-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: annalist.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 03:28:12 2027 GMT
  host: annalist.io
  hsts: true
  hsts_max_age: 31536000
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
name: Annalist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Annalist, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Annalist
provider_slug: annalist-io
slug: annalist-io-domain-security
source_filename: annalist-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: annalist.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:28:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: annalist.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/annalist-io/security/annalist-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Financial Data
- Financial Statements
- Fundamentals
- SEC Filings
- Credit
- MCP
- Open Data
---
