---
api_specs:
- filename: ecomsource-ai-pricing-offers-api-openapi.yml
  format: yaml
  label: Ecomsource.ai Pricing & Offers API
  slug: ecomsource-ai-pricing-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomsource-ai/openapi/ecomsource-ai-pricing-offers-api-openapi.yml
- filename: ecomsource-ai-product-search-api-openapi.yml
  format: yaml
  label: Ecomsource.ai Product Search API
  slug: ecomsource-ai-product-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomsource-ai/openapi/ecomsource-ai-product-search-api-openapi.yml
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
  domain: ecomsource.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 22:37:29 2027 GMT
  host: www.ecomsource.ai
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
- cert_expires: Jan 31 22:37:29 2027 GMT
  host: api.ecomsource.ai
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
name: Ecomsource.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ecomsource.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ecomsource.ai
provider_slug: ecomsource-ai
slug: ecomsource-ai-domain-security
source_filename: ecomsource-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ecomsource.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 22:37:29 2027 GMT\n  hsts: false\n- host: api.ecomsource.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 22:37:29 2027 GMT\n  hsts: null\ndomains:\n- domain: ecomsource.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecomsource-ai/security/ecomsource-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Barcodes
- Product Data
- Amazon
---
