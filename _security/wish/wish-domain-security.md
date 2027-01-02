---
api_specs:
- filename: wish-brands-api-openapi.yml
  format: yaml
  label: Wish Brands API
  slug: wish-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-brands-api-openapi.yml
- filename: wish-bulk-products-api-openapi.yml
  format: yaml
  label: Wish Bulk Products API
  slug: wish-bulk-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-bulk-products-api-openapi.yml
- filename: wish-currencies-api-openapi.yml
  format: yaml
  label: Wish Currencies API
  slug: wish-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-currencies-api-openapi.yml
- filename: wish-eu-product-compliance-api-openapi.yml
  format: yaml
  label: Wish EU Product Compliance API
  slug: wish-eu-product-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-eu-product-compliance-api-openapi.yml
- filename: wish-france-epr-compliance-api-openapi.yml
  format: yaml
  label: Wish France EPR Compliance API
  slug: wish-france-epr-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-france-epr-compliance-api-openapi.yml
- filename: wish-germany-epr-compliance-api-openapi.yml
  format: yaml
  label: Wish Germany EPR Compliance API
  slug: wish-germany-epr-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-germany-epr-compliance-api-openapi.yml
- filename: wish-merchant-api-openapi.yml
  format: yaml
  label: Wish Merchant API
  slug: wish-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-merchant-api-openapi.yml
- filename: wish-orders-api-openapi.yml
  format: yaml
  label: Wish Orders API
  slug: wish-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-orders-api-openapi.yml
- filename: wish-payments-api-openapi.yml
  format: yaml
  label: Wish Payments API
  slug: wish-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-payments-api-openapi.yml
- filename: wish-penalties-api-openapi.yml
  format: yaml
  label: Wish Penalties API
  slug: wish-penalties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-penalties-api-openapi.yml
- filename: wish-productboost-api-openapi.yml
  format: yaml
  label: Wish ProductBoost API
  slug: wish-productboost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-productboost-api-openapi.yml
- filename: wish-products-api-openapi.yml
  format: yaml
  label: Wish Products API
  slug: wish-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-products-api-openapi.yml
- filename: wish-promotions-platform-api-openapi.yml
  format: yaml
  label: Wish Promotions Platform API
  slug: wish-promotions-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-promotions-platform-api-openapi.yml
- filename: wish-ratings-api-openapi.yml
  format: yaml
  label: Wish Ratings API
  slug: wish-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-ratings-api-openapi.yml
- filename: wish-taxonomy-api-openapi.yml
  format: yaml
  label: Wish Taxonomy API
  slug: wish-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-taxonomy-api-openapi.yml
- filename: wish-tickets-api-openapi.yml
  format: yaml
  label: Wish Tickets API
  slug: wish-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-tickets-api-openapi.yml
- filename: wish-unification-initiative-api-openapi.yml
  format: yaml
  label: Wish Unification Initiative API
  slug: wish-unification-initiative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-unification-initiative-api-openapi.yml
- filename: wish-variations-api-openapi.yml
  format: yaml
  label: Wish Variations API
  slug: wish-variations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-variations-api-openapi.yml
- filename: wish-videos-api-openapi.yml
  format: yaml
  label: Wish Videos API
  slug: wish-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-videos-api-openapi.yml
- filename: wish-webhook-api-openapi.yml
  format: yaml
  label: Wish Webhook API
  slug: wish-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-webhook-api-openapi.yml
- filename: wish-oauth-api-openapi.yml
  format: yaml
  label: Wish O Auth API
  slug: wish-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wish/openapi/wish-oauth-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wish.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: wish.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 11:29:22 2027 GMT
  host: merchant.wish.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wish Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wish, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Wish
provider_slug: wish
slug: wish-domain-security
source_filename: wish-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wish.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: merchant.wish.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:29:22 2027 GMT\n  hsts: null\ndomains:\n- domain: wish.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wish/security/wish-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Marketplace
- Retail
- Merchants
- Order
- Product
- Fulfillment
- Shopping
- OAuth
- Authentication
---
