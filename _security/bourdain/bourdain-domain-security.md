---
api_specs:
- filename: bourdain-acp-checkout-api-openapi.yml
  format: yaml
  label: Bourdain Acp Checkout API
  slug: bourdain-acp-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-checkout-api-openapi.yml
- filename: bourdain-acp-confirm-api-openapi.yml
  format: yaml
  label: Bourdain Acp Confirm API
  slug: bourdain-acp-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-confirm-api-openapi.yml
- filename: bourdain-acp-payment-api-openapi.yml
  format: yaml
  label: Bourdain Acp Payment API
  slug: bourdain-acp-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-payment-api-openapi.yml
- filename: bourdain-acp-product-api-openapi.yml
  format: yaml
  label: Bourdain Acp Product API
  slug: bourdain-acp-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-product-api-openapi.yml
- filename: bourdain-acp-products-api-openapi.yml
  format: yaml
  label: Bourdain Acp Products API
  slug: bourdain-acp-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-products-api-openapi.yml
- filename: bourdain-mcp-server-api-openapi.yml
  format: yaml
  label: Bourdain Mcp Server API
  slug: bourdain-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-mcp-server-api-openapi.yml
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
  domain: bourdain.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 18:35:03 2027 GMT
  host: bourdain.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 19:59:53 2027 GMT
  host: www.bourdain.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bourdain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bourdain, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bourdain
provider_slug: bourdain
slug: bourdain-domain-security
source_filename: bourdain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bourdain.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:35:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.bourdain.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:59:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bourdain.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bourdain/security/bourdain-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Trading Cards
- Artificial Intelligence
- E-Commerce
- Collectibles
---
