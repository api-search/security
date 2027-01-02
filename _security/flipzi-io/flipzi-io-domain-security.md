---
api_specs:
- filename: flipzi-io-cards-api-openapi.yml
  format: yaml
  label: Flipzi Cards API
  slug: flipzi-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-cards-api-openapi.yml
- filename: flipzi-io-catalog-api-openapi.yml
  format: yaml
  label: Flipzi Catalog API
  slug: flipzi-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-catalog-api-openapi.yml
- filename: flipzi-io-market-api-openapi.yml
  format: yaml
  label: Flipzi Market API
  slug: flipzi-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-market-api-openapi.yml
- filename: flipzi-io-meta-api-openapi.yml
  format: yaml
  label: Flipzi Meta API
  slug: flipzi-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-meta-api-openapi.yml
- filename: flipzi-io-scanning-api-openapi.yml
  format: yaml
  label: Flipzi Scanning API
  slug: flipzi-io-scanning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-scanning-api-openapi.yml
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
  domain: flipzi.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 16:24:35 2027 GMT
  host: flipzi.io
  hsts: true
  hsts_max_age: 300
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
- cert_expires: Feb  5 09:57:02 2027 GMT
  host: data.flipzi.io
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
name: Flipzi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flipzi, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Flipzi
provider_slug: flipzi-io
slug: flipzi-io-domain-security
source_filename: flipzi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flipzi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 16:24:35 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: data.flipzi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:57:02 2027 GMT\n  hsts: null\ndomains:\n- domain: flipzi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flipzi-io/security/flipzi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trading Cards
- Market Data
- Pricing
---
