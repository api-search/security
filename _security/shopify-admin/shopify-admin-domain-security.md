---
api_specs:
- filename: shopify-admin-webhooks-asyncapi.yml
  format: yaml
  label: Shopify Webhooks
  slug: shopify-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/shopify-admin/asyncapi/shopify-admin-webhooks-asyncapi.yml
- filename: shopify-admin-collections-api-openapi.yml
  format: yaml
  label: Shopify Admin API Collections API
  slug: shopify-admin-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopify-admin/openapi/shopify-admin-collections-api-openapi.yml
- filename: shopify-admin-customers-api-openapi.yml
  format: yaml
  label: Shopify Admin API Customers API
  slug: shopify-admin-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopify-admin/openapi/shopify-admin-customers-api-openapi.yml
- filename: shopify-admin-inventory-api-openapi.yml
  format: yaml
  label: Shopify Admin API Inventory API
  slug: shopify-admin-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopify-admin/openapi/shopify-admin-inventory-api-openapi.yml
- filename: shopify-admin-locations-api-openapi.yml
  format: yaml
  label: Shopify Admin API Locations API
  slug: shopify-admin-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopify-admin/openapi/shopify-admin-locations-api-openapi.yml
- filename: shopify-admin-orders-api-openapi.yml
  format: yaml
  label: Shopify Admin API Orders API
  slug: shopify-admin-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopify-admin/openapi/shopify-admin-orders-api-openapi.yml
- filename: shopify-admin-products-api-openapi.yml
  format: yaml
  label: Shopify Admin API Products API
  slug: shopify-admin-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopify-admin/openapi/shopify-admin-products-api-openapi.yml
- filename: shopify-admin-shop-api-openapi.yml
  format: yaml
  label: Shopify Admin API Shop API
  slug: shopify-admin-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopify-admin/openapi/shopify-admin-shop-api-openapi.yml
- filename: shopify-admin-webhooks-api-openapi.yml
  format: yaml
  label: Shopify Admin API Webhooks API
  slug: shopify-admin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopify-admin/openapi/shopify-admin-webhooks-api-openapi.yml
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
  domain: shopify.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb  5 07:53:28 2027 GMT
  host: shopify.dev
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shopify Admin API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shopify Admin API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Shopify Admin API
provider_slug: shopify-admin
slug: shopify-admin-domain-security
source_filename: shopify-admin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shopify.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:53:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: shopify.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopify-admin/security/shopify-admin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commerce
- E-Commerce
- Admin
- Product
- Order
- Customers
---
