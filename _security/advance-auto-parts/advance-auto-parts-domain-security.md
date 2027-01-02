---
api_specs:
- filename: advance-auto-parts-cart-api-openapi.yml
  format: yaml
  label: Advance Auto Parts Cart API
  slug: advance-auto-parts-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-auto-parts/openapi/advance-auto-parts-cart-api-openapi.yml
- filename: advance-auto-parts-inventory-api-openapi.yml
  format: yaml
  label: Advance Auto Parts Inventory API
  slug: advance-auto-parts-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-auto-parts/openapi/advance-auto-parts-inventory-api-openapi.yml
- filename: advance-auto-parts-loyalty-api-openapi.yml
  format: yaml
  label: Advance Auto Parts Loyalty API
  slug: advance-auto-parts-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-auto-parts/openapi/advance-auto-parts-loyalty-api-openapi.yml
- filename: advance-auto-parts-orders-api-openapi.yml
  format: yaml
  label: Advance Auto Parts Orders API
  slug: advance-auto-parts-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-auto-parts/openapi/advance-auto-parts-orders-api-openapi.yml
- filename: advance-auto-parts-products-api-openapi.yml
  format: yaml
  label: Advance Auto Parts Products API
  slug: advance-auto-parts-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-auto-parts/openapi/advance-auto-parts-products-api-openapi.yml
- filename: advance-auto-parts-stores-api-openapi.yml
  format: yaml
  label: Advance Auto Parts Stores API
  slug: advance-auto-parts-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-auto-parts/openapi/advance-auto-parts-stores-api-openapi.yml
- filename: advance-auto-parts-vehicles-api-openapi.yml
  format: yaml
  label: Advance Auto Parts Vehicles API
  slug: advance-auto-parts-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-auto-parts/openapi/advance-auto-parts-vehicles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: advanceautoparts.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.advanceautoparts.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: api.advanceautoparts.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Advance Auto Parts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Advance Auto Parts, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Advance Auto Parts
provider_slug: advance-auto-parts
slug: advance-auto-parts-domain-security
source_filename: advance-auto-parts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.advanceautoparts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\n- host: api.advanceautoparts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: advanceautoparts.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/advance-auto-parts/security/advance-auto-parts-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- E-Commerce
- Parts Catalog
- Retail
- Supply Chain
- Fortune 500
---
