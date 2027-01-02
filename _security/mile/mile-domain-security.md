---
api_specs:
- filename: mile-aramex-api-openapi.yml
  format: yaml
  label: Mile Aramex API
  slug: mile-aramex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-aramex-api-openapi.yml
- filename: mile-customers-api-openapi.yml
  format: yaml
  label: Mile Customers API
  slug: mile-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-customers-api-openapi.yml
- filename: mile-debug-api-openapi.yml
  format: yaml
  label: Mile Debug API
  slug: mile-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-debug-api-openapi.yml
- filename: mile-drivers-api-openapi.yml
  format: yaml
  label: Mile Drivers API
  slug: mile-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-drivers-api-openapi.yml
- filename: mile-export-api-openapi.yml
  format: yaml
  label: Mile Export API
  slug: mile-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-export-api-openapi.yml
- filename: mile-login-api-openapi.yml
  format: yaml
  label: Mile Login API
  slug: mile-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-login-api-openapi.yml
- filename: mile-order-api-openapi.yml
  format: yaml
  label: Mile Order API
  slug: mile-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-order-api-openapi.yml
- filename: mile-order-optimization-api-openapi.yml
  format: yaml
  label: Mile Order Optimization API
  slug: mile-order-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-order-optimization-api-openapi.yml
- filename: mile-order-webhook-api-openapi.yml
  format: yaml
  label: Mile Order Webhook API
  slug: mile-order-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-order-webhook-api-openapi.yml
- filename: mile-order-with-dynamic-merchant-api-openapi.yml
  format: yaml
  label: Mile Order With Dynamic Merchant API
  slug: mile-order-with-dynamic-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-order-with-dynamic-merchant-api-openapi.yml
- filename: mile-payment-terms-api-openapi.yml
  format: yaml
  label: Mile Payment Terms API
  slug: mile-payment-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-payment-terms-api-openapi.yml
- filename: mile-products-api-openapi.yml
  format: yaml
  label: Mile Products API
  slug: mile-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-products-api-openapi.yml
- filename: mile-promotion-bundle-api-openapi.yml
  format: yaml
  label: Mile Promotion Bundle API
  slug: mile-promotion-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-promotion-bundle-api-openapi.yml
- filename: mile-routes-api-openapi.yml
  format: yaml
  label: Mile Routes API
  slug: mile-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-routes-api-openapi.yml
- filename: mile-settlement-webhook-api-openapi.yml
  format: yaml
  label: Mile Settlement Webhook API
  slug: mile-settlement-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-settlement-webhook-api-openapi.yml
- filename: mile-vehicles-api-openapi.yml
  format: yaml
  label: Mile Vehicles API
  slug: mile-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-vehicles-api-openapi.yml
- filename: mile-warehouse-inbound-orders-api-openapi.yml
  format: yaml
  label: Mile Warehouse Inbound Orders API
  slug: mile-warehouse-inbound-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-warehouse-inbound-orders-api-openapi.yml
- filename: mile-webhooks-api-openapi.yml
  format: yaml
  label: Mile Webhooks API
  slug: mile-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mile/openapi/mile-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: milenow.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 12 05:15:43 2027 GMT
  host: milenow.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 05:15:43 2027 GMT
  host: lastmile.milenow.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mile, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Mile
provider_slug: mile
slug: mile-domain-security
source_filename: mile-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: milenow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:15:43 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: lastmile.milenow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:15:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: milenow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mile/security/mile-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Supply Chain
- Last Mile Delivery
- Order Management
- Warehouse Management
- Transportation Management
- Fulfillment
- Shipping
- Webhook
- Route Optimization
---
