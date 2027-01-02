---
api_specs:
- filename: akta-pro-company-api-openapi.yml
  format: yaml
  label: akta.pro Company API
  slug: akta-pro-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-company-api-openapi.yml
- filename: akta-pro-list-generation-api-openapi.yml
  format: yaml
  label: akta.pro List Generation API
  slug: akta-pro-list-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-list-generation-api-openapi.yml
- filename: akta-pro-news-api-openapi.yml
  format: yaml
  label: akta.pro News API
  slug: akta-pro-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-news-api-openapi.yml
- filename: akta-pro-reviews-api-openapi.yml
  format: yaml
  label: akta.pro Reviews API
  slug: akta-pro-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-reviews-api-openapi.yml
- filename: akta-pro-supporting-apis-api-openapi.yml
  format: yaml
  label: akta.pro Supporting APIs API
  slug: akta-pro-supporting-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-supporting-apis-api-openapi.yml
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
  domain: akta.pro
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - postman
hosts:
- cert_expires: Jan 26 07:09:22 2027 GMT
  host: akta.pro
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 04:19:42 2027 GMT
  host: docs.akta.pro
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 07:09:22 2027 GMT
  host: mcp.akta.pro
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: akta.pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for akta.pro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: akta.pro
provider_slug: akta-pro
slug: akta-pro-domain-security
source_filename: akta-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: akta.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 07:09:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.akta.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:19:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.akta.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 07:09:22 2027 GMT\n  hsts: null\ndomains:\n- domain: akta.pro\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/akta-pro/security/akta-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Company Data
- Company Intelligence
- News
- Alternative Data
- Private Companies
- Firmographics
- Data Enrichment
- Signals
- MCP
- Market Intelligence
---
