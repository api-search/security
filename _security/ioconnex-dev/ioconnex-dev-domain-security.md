---
api_specs:
- filename: ioconnex-dev-affiliate-api-openapi.yml
  format: yaml
  label: ioconnex-dev Affiliate API
  slug: ioconnex-dev-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-affiliate-api-openapi.yml
- filename: ioconnex-dev-billing-api-openapi.yml
  format: yaml
  label: ioconnex-dev Billing API
  slug: ioconnex-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-billing-api-openapi.yml
- filename: ioconnex-dev-convert-api-openapi.yml
  format: yaml
  label: ioconnex-dev Convert API
  slug: ioconnex-dev-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-convert-api-openapi.yml
- filename: ioconnex-dev-fetch-api-openapi.yml
  format: yaml
  label: ioconnex-dev Fetch API
  slug: ioconnex-dev-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-fetch-api-openapi.yml
- filename: ioconnex-dev-health-api-openapi.yml
  format: yaml
  label: ioconnex-dev Health API
  slug: ioconnex-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-health-api-openapi.yml
- filename: ioconnex-dev-paid-api-openapi.yml
  format: yaml
  label: ioconnex-dev Paid API
  slug: ioconnex-dev-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-paid-api-openapi.yml
- filename: ioconnex-dev-price-api-openapi.yml
  format: yaml
  label: ioconnex-dev Price API
  slug: ioconnex-dev-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-price-api-openapi.yml
- filename: ioconnex-dev-search-api-openapi.yml
  format: yaml
  label: ioconnex-dev Search API
  slug: ioconnex-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-search-api-openapi.yml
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
  domain: ioconnex.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 20:55:37 2027 GMT
  host: ioconnex.dev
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
- cert_expires: Feb 21 19:45:20 2027 GMT
  host: convert.ioconnex.dev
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
name: ioconnex-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ioconnex-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ioconnex-dev
provider_slug: ioconnex-dev
slug: ioconnex-dev-domain-security
source_filename: ioconnex-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ioconnex.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 20:55:37 2027 GMT\n  hsts: false\n- host: convert.ioconnex.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:45:20 2027 GMT\n  hsts: false\ndomains:\n- domain: ioconnex.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ioconnex-dev/security/ioconnex-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- MCP
- Search
- Document Conversion
- Price Tracking
---
