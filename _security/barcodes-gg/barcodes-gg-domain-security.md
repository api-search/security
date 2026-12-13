---
api_specs:
- filename: barcodes-gg-account-api-openapi.yml
  format: yaml
  label: Barcodes.GG Account API
  slug: barcodes-gg-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-account-api-openapi.yml
- filename: barcodes-gg-barcodes-api-openapi.yml
  format: yaml
  label: Barcodes.GG Barcodes API
  slug: barcodes-gg-barcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-barcodes-api-openapi.yml
- filename: barcodes-gg-images-api-openapi.yml
  format: yaml
  label: Barcodes.GG Images API
  slug: barcodes-gg-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-images-api-openapi.yml
- filename: barcodes-gg-legacy-v1-api-openapi.yml
  format: yaml
  label: Barcodes.GG Legacy v1 API
  slug: barcodes-gg-legacy-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-legacy-v1-api-openapi.yml
- filename: barcodes-gg-products-api-openapi.yml
  format: yaml
  label: Barcodes.GG Products API
  slug: barcodes-gg-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-products-api-openapi.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:mail@barcodes.gg"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: barcodes.gg
  spf: true
hosts:
- cert_expires: Jan  5 14:41:14 2027 GMT
  host: barcodes.gg
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Barcodes.GG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Barcodes.GG, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Barcodes.GG
provider_slug: barcodes-gg
slug: barcodes-gg-domain-security
source_filename: barcodes-gg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: barcodes.gg\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 14:41:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: barcodes.gg\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:mail@barcodes.gg\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/barcodes-gg/security/barcodes-gg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Barcodes
- Sneaker
- Streetwear
---
