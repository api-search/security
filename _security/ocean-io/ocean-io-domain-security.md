---
api_specs:
- filename: ocean-io-autocomplete-api-openapi.yml
  format: yaml
  label: Ocean.io Autocomplete API
  slug: ocean-io-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-io/openapi/ocean-io-autocomplete-api-openapi.yml
- filename: ocean-io-enrich-api-openapi.yml
  format: yaml
  label: Ocean.io Enrich API
  slug: ocean-io-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-io/openapi/ocean-io-enrich-api-openapi.yml
- filename: ocean-io-lookup-api-openapi.yml
  format: yaml
  label: Ocean.io Lookup API
  slug: ocean-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-io/openapi/ocean-io-lookup-api-openapi.yml
- filename: ocean-io-ocean-io-api-documentation-api-openapi.yml
  format: yaml
  label: Ocean.io API Documentation API
  slug: ocean-io-ocean-io-api-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-io/openapi/ocean-io-ocean-io-api-documentation-api-openapi.yml
- filename: ocean-io-other-api-openapi.yml
  format: yaml
  label: Ocean.io Other API
  slug: ocean-io-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-io/openapi/ocean-io-other-api-openapi.yml
- filename: ocean-io-reveal-api-openapi.yml
  format: yaml
  label: Ocean.io Reveal API
  slug: ocean-io-reveal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-io/openapi/ocean-io-reveal-api-openapi.yml
- filename: ocean-io-search-api-openapi.yml
  format: yaml
  label: Ocean.io Search API
  slug: ocean-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-io/openapi/ocean-io-search-api-openapi.yml
- filename: ocean-io-segmentation-api-openapi.yml
  format: yaml
  label: Ocean.io Segmentation API
  slug: ocean-io-segmentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-io/openapi/ocean-io-segmentation-api-openapi.yml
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
  domain: ocean.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 25 06:59:02 2027 GMT
  host: ocean.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  6 07:45:47 2027 GMT
  host: app.ocean.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  6 07:45:47 2027 GMT
  host: api.ocean.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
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
name: Ocean.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ocean.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ocean.io
provider_slug: ocean-io
slug: ocean-io-domain-security
source_filename: ocean-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ocean.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:59:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.ocean.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 07:45:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ocean.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 07:45:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ocean.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ocean-io/security/ocean-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sales Intelligence
- B2B
- Data Enrichment
- Lookalike
- Account Based Marketing
- Prospecting
- Company Data
- People Data
- Contact Data
- Segmentation
- Go-To-Market
- MCP
---
