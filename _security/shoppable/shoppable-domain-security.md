---
api_specs:
- filename: shoppable-catalog-api-openapi.yml
  format: yaml
  label: Shoppable Catalog API
  slug: shoppable-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-catalog-api-openapi.yml
- filename: shoppable-checkout-api-openapi.yml
  format: yaml
  label: Shoppable Checkout API
  slug: shoppable-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-checkout-api-openapi.yml
- filename: shoppable-merchants-api-openapi.yml
  format: yaml
  label: Shoppable Merchants API
  slug: shoppable-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-merchants-api-openapi.yml
- filename: shoppable-orderdata-api-openapi.yml
  format: yaml
  label: Shoppable OrderData API
  slug: shoppable-orderdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-orderdata-api-openapi.yml
- filename: shoppable-orders-api-openapi.yml
  format: yaml
  label: Shoppable Orders API
  slug: shoppable-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-orders-api-openapi.yml
- filename: shoppable-products-api-openapi.yml
  format: yaml
  label: Shoppable Products API
  slug: shoppable-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shoppable.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: shoppable.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 10:36:30 2027 GMT
  host: about.shoppable.com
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
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: cloud.shoppable.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shoppable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shoppable, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shoppable
provider_slug: shoppable
slug: shoppable-domain-security
source_filename: shoppable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shoppable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\n- host: about.shoppable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:36:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cloud.shoppable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: shoppable.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shoppable/security/shoppable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Commerce
- E-Commerce
- Checkout
- Catalog
- Payments
- Agentic Commerce
- MCP
- Embeddable Commerce
- Retail
---
