---
api_specs:
- filename: rentle-api-keys-api-openapi.yml
  format: yaml
  label: Rentle API Keys API
  slug: rentle-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-api-keys-api-openapi.yml
- filename: rentle-categories-api-openapi.yml
  format: yaml
  label: Rentle Categories API
  slug: rentle-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-categories-api-openapi.yml
- filename: rentle-customers-api-openapi.yml
  format: yaml
  label: Rentle Customers API
  slug: rentle-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-customers-api-openapi.yml
- filename: rentle-discount-codes-api-openapi.yml
  format: yaml
  label: Rentle Discount Codes API
  slug: rentle-discount-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-discount-codes-api-openapi.yml
- filename: rentle-inventory-articles-api-openapi.yml
  format: yaml
  label: Rentle Inventory Articles API
  slug: rentle-inventory-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-inventory-articles-api-openapi.yml
- filename: rentle-inventory-skus-api-openapi.yml
  format: yaml
  label: Rentle Inventory SKUs API
  slug: rentle-inventory-skus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-inventory-skus-api-openapi.yml
- filename: rentle-merchant-api-openapi.yml
  format: yaml
  label: Rentle Merchant API
  slug: rentle-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-merchant-api-openapi.yml
- filename: rentle-orders-api-openapi.yml
  format: yaml
  label: Rentle Orders API
  slug: rentle-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-orders-api-openapi.yml
- filename: rentle-products-api-openapi.yml
  format: yaml
  label: Rentle Products API
  slug: rentle-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-products-api-openapi.yml
- filename: rentle-stores-api-openapi.yml
  format: yaml
  label: Rentle Stores API
  slug: rentle-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-stores-api-openapi.yml
- filename: rentle-webhooks-api-openapi.yml
  format: yaml
  label: Rentle Webhooks API
  slug: rentle-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-webhooks-api-openapi.yml
- filename: rentle-order-api-openapi.yml
  format: yaml
  label: Rentle Order API
  slug: rentle-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-order-api-openapi.yml
- filename: rentle-product-api-openapi.yml
  format: yaml
  label: Rentle Product API
  slug: rentle-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentle/openapi/rentle-product-api-openapi.yml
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
  domain: twicecommerce.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rentle.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 10:38:17 2027 GMT
  host: www.twicecommerce.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  2 01:04:00 2027 GMT
  host: api.rentle.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 20:32:46 2027 GMT
  host: api.twicecommerce.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rentle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rentle, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rentle
provider_slug: rentle
slug: rentle-domain-security
source_filename: rentle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.twicecommerce.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 10:38:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rentle.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 01:04:00 2027 GMT\n  hsts: null\n- host: api.twicecommerce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:32:46 2027 GMT\n  hsts: null\ndomains:\n- domain: twicecommerce.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rentle.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rentle/security/rentle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Rentals
- Commerce
- E-Commerce
- Circular Economy
- Resale
- Subscription
- Booking
- Webhook
- Software-as-a-Service
---
