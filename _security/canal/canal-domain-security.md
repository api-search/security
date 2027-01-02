---
api_specs:
- filename: canal-csv-api-openapi.yml
  format: yaml
  label: Canal CSV API
  slug: canal-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-csv-api-openapi.yml
- filename: canal-fulfillments-api-openapi.yml
  format: yaml
  label: Canal Fulfillments API
  slug: canal-fulfillments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-fulfillments-api-openapi.yml
- filename: canal-markets-api-openapi.yml
  format: yaml
  label: Canal Markets API
  slug: canal-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-markets-api-openapi.yml
- filename: canal-max-shipping-rates-api-openapi.yml
  format: yaml
  label: Canal Max Shipping Rates API
  slug: canal-max-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-max-shipping-rates-api-openapi.yml
- filename: canal-orders-api-openapi.yml
  format: yaml
  label: Canal Orders API
  slug: canal-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-orders-api-openapi.yml
- filename: canal-product-sets-api-openapi.yml
  format: yaml
  label: Canal Product Sets API
  slug: canal-product-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-product-sets-api-openapi.yml
- filename: canal-products-api-openapi.yml
  format: yaml
  label: Canal Products API
  slug: canal-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-products-api-openapi.yml
- filename: canal-refunds-api-openapi.yml
  format: yaml
  label: Canal Refunds API
  slug: canal-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-refunds-api-openapi.yml
- filename: canal-returns-api-openapi.yml
  format: yaml
  label: Canal Returns API
  slug: canal-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-returns-api-openapi.yml
- filename: canal-selection-api-openapi.yml
  format: yaml
  label: Canal Selection API
  slug: canal-selection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-selection-api-openapi.yml
- filename: canal-shipping-api-openapi.yml
  format: yaml
  label: Canal Shipping API
  slug: canal-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-shipping-api-openapi.yml
- filename: canal-shipping-rates-api-openapi.yml
  format: yaml
  label: Canal Shipping Rates API
  slug: canal-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-shipping-rates-api-openapi.yml
- filename: canal-shops-api-openapi.yml
  format: yaml
  label: Canal Shops API
  slug: canal-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-shops-api-openapi.yml
- filename: canal-tax-and-shipping-api-openapi.yml
  format: yaml
  label: Canal Tax And Shipping API
  slug: canal-tax-and-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-tax-and-shipping-api-openapi.yml
- filename: canal-tax-api-openapi.yml
  format: yaml
  label: Canal Tax API
  slug: canal-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-tax-api-openapi.yml
- filename: canal-variants-api-openapi.yml
  format: yaml
  label: Canal Variants API
  slug: canal-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-variants-api-openapi.yml
- filename: canal-webhooks-api-openapi.yml
  format: yaml
  label: Canal Webhooks API
  slug: canal-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-webhooks-api-openapi.yml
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
  domain: shopcanal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 14:05:20 2027 GMT
  host: www.shopcanal.com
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
- cert_expires: Feb 25 18:33:46 2027 GMT
  host: docs.shopcanal.com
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
- cert_expires: Feb 16 14:05:20 2027 GMT
  host: api.shopcanal.com
  hsts: null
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
name: Canal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Canal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Canal
provider_slug: canal
slug: canal-domain-security
source_filename: canal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shopcanal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 14:05:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.shopcanal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:33:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.shopcanal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 14:05:20 2027 GMT\n  hsts: null\ndomains:\n- domain: shopcanal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canal/security/canal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Dropshipping
- Marketplace
- Commerce
- Retail
- Fulfillment
- Order
- Product
- Webhook
---
