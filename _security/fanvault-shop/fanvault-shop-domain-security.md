---
api_specs:
- filename: fanvault-shop-analytics-api-openapi.yml
  format: yaml
  label: fanvault-shop Analytics API
  slug: fanvault-shop-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-analytics-api-openapi.yml
- filename: fanvault-shop-context-api-openapi.yml
  format: yaml
  label: fanvault-shop Context API
  slug: fanvault-shop-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-context-api-openapi.yml
- filename: fanvault-shop-digital-products-api-openapi.yml
  format: yaml
  label: fanvault-shop Digital Products API
  slug: fanvault-shop-digital-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-digital-products-api-openapi.yml
- filename: fanvault-shop-link-in-bio-api-openapi.yml
  format: yaml
  label: fanvault-shop Link in Bio API
  slug: fanvault-shop-link-in-bio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-link-in-bio-api-openapi.yml
- filename: fanvault-shop-listings-api-openapi.yml
  format: yaml
  label: fanvault-shop Listings API
  slug: fanvault-shop-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-listings-api-openapi.yml
- filename: fanvault-shop-media-api-openapi.yml
  format: yaml
  label: fanvault-shop Media API
  slug: fanvault-shop-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-media-api-openapi.yml
- filename: fanvault-shop-messages-api-openapi.yml
  format: yaml
  label: fanvault-shop Messages API
  slug: fanvault-shop-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-messages-api-openapi.yml
- filename: fanvault-shop-orders-api-openapi.yml
  format: yaml
  label: fanvault-shop Orders API
  slug: fanvault-shop-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-orders-api-openapi.yml
- filename: fanvault-shop-payments-api-openapi.yml
  format: yaml
  label: fanvault-shop Payments API
  slug: fanvault-shop-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-payments-api-openapi.yml
- filename: fanvault-shop-posts-api-openapi.yml
  format: yaml
  label: fanvault-shop Posts API
  slug: fanvault-shop-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-posts-api-openapi.yml
- filename: fanvault-shop-profile-api-openapi.yml
  format: yaml
  label: fanvault-shop Profile API
  slug: fanvault-shop-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-profile-api-openapi.yml
- filename: fanvault-shop-scheduling-api-openapi.yml
  format: yaml
  label: fanvault-shop Scheduling API
  slug: fanvault-shop-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-scheduling-api-openapi.yml
- filename: fanvault-shop-social-api-openapi.yml
  format: yaml
  label: fanvault-shop Social API
  slug: fanvault-shop-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-social-api-openapi.yml
- filename: fanvault-shop-wishlist-api-openapi.yml
  format: yaml
  label: fanvault-shop Wishlist API
  slug: fanvault-shop-wishlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanvault-shop/openapi/fanvault-shop-wishlist-api-openapi.yml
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
  domain: fanvault.shop
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 02:21:49 2027 GMT
  host: fanvault.shop
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: fanvault-shop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fanvault-shop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: fanvault-shop
provider_slug: fanvault-shop
slug: fanvault-shop-domain-security
source_filename: fanvault-shop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fanvault.shop\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:21:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fanvault.shop\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fanvault-shop/security/fanvault-shop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Creator Commerce
- Marketplace
- Payments
- Subscription
- Shipping
---
