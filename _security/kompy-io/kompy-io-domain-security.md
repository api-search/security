---
api_specs:
- filename: kompy-io-account-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Account API
  slug: kompy-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-account-api-openapi.yml
- filename: kompy-io-categories-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Categories API
  slug: kompy-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-categories-api-openapi.yml
- filename: kompy-io-history-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy History API
  slug: kompy-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-history-api-openapi.yml
- filename: kompy-io-offers-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Offers API
  slug: kompy-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-offers-api-openapi.yml
- filename: kompy-io-products-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Products API
  slug: kompy-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-products-api-openapi.yml
- filename: kompy-io-reviews-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Reviews API
  slug: kompy-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-reviews-api-openapi.yml
- filename: kompy-io-search-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Search API
  slug: kompy-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-search-api-openapi.yml
- filename: kompy-io-sellers-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Sellers API
  slug: kompy-io-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-sellers-api-openapi.yml
- filename: kompy-io-system-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy System API
  slug: kompy-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kompy.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 02:52:49 2027 GMT
  host: kompy.io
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
name: Walmart MCP Server by Kompy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Walmart MCP Server by Kompy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Walmart MCP Server by Kompy
provider_slug: kompy-io
slug: kompy-io-domain-security
source_filename: kompy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kompy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:52:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kompy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kompy-io/security/kompy-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Walmart
- Data
- MCP
---
