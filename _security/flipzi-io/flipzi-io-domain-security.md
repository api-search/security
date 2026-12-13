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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: flipzi.io
  spf: true
hosts:
- cert_expires: Feb  1 16:24:35 2027 GMT
  host: flipzi.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flipzi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flipzi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Flipzi
provider_slug: flipzi-io
slug: flipzi-io-domain-security
source_filename: flipzi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flipzi.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 16:24:35 2027 GMT\n  hsts: false\ndomains:\n- domain: flipzi.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flipzi-io/security/flipzi-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Trading Cards
- Market Data
- Pricing
---
