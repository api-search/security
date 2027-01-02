---
api_specs:
- filename: atlas-kitchen-addresses-api-openapi.yml
  format: yaml
  label: Atlas Addresses API
  slug: atlas-kitchen-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-addresses-api-openapi.yml
- filename: atlas-kitchen-brands-api-openapi.yml
  format: yaml
  label: Atlas Brands API
  slug: atlas-kitchen-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-brands-api-openapi.yml
- filename: atlas-kitchen-cart-api-openapi.yml
  format: yaml
  label: Atlas Cart API
  slug: atlas-kitchen-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-cart-api-openapi.yml
- filename: atlas-kitchen-carts-api-openapi.yml
  format: yaml
  label: Atlas Carts API
  slug: atlas-kitchen-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-carts-api-openapi.yml
- filename: atlas-kitchen-cash-vouchers-api-openapi.yml
  format: yaml
  label: Atlas Cash Vouchers API
  slug: atlas-kitchen-cash-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-cash-vouchers-api-openapi.yml
- filename: atlas-kitchen-channel-api-openapi.yml
  format: yaml
  label: Atlas Channel API
  slug: atlas-kitchen-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-channel-api-openapi.yml
- filename: atlas-kitchen-loyalty-api-openapi.yml
  format: yaml
  label: Atlas Loyalty API
  slug: atlas-kitchen-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-loyalty-api-openapi.yml
- filename: atlas-kitchen-menu-api-openapi.yml
  format: yaml
  label: Atlas Menu API
  slug: atlas-kitchen-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-menu-api-openapi.yml
- filename: atlas-kitchen-menus-api-openapi.yml
  format: yaml
  label: Atlas Menus API
  slug: atlas-kitchen-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-menus-api-openapi.yml
- filename: atlas-kitchen-order-api-openapi.yml
  format: yaml
  label: Atlas Order API
  slug: atlas-kitchen-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-order-api-openapi.yml
- filename: atlas-kitchen-outlets-api-openapi.yml
  format: yaml
  label: Atlas Outlets API
  slug: atlas-kitchen-outlets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-outlets-api-openapi.yml
- filename: atlas-kitchen-payment-api-openapi.yml
  format: yaml
  label: Atlas Payment API
  slug: atlas-kitchen-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-payment-api-openapi.yml
- filename: atlas-kitchen-profile-api-openapi.yml
  format: yaml
  label: Atlas Profile API
  slug: atlas-kitchen-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-profile-api-openapi.yml
- filename: atlas-kitchen-sign-in-api-openapi.yml
  format: yaml
  label: Atlas Sign in API
  slug: atlas-kitchen-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-sign-in-api-openapi.yml
- filename: atlas-kitchen-stocks-api-openapi.yml
  format: yaml
  label: Atlas Stocks API
  slug: atlas-kitchen-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-stocks-api-openapi.yml
- filename: atlas-kitchen-tables-api-openapi.yml
  format: yaml
  label: Atlas Tables API
  slug: atlas-kitchen-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-tables-api-openapi.yml
- filename: atlas-kitchen-timeslots-api-openapi.yml
  format: yaml
  label: Atlas Timeslots API
  slug: atlas-kitchen-timeslots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-timeslots-api-openapi.yml
- filename: atlas-kitchen-users-api-openapi.yml
  format: yaml
  label: Atlas Users API
  slug: atlas-kitchen-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-users-api-openapi.yml
- filename: atlas-kitchen-orders-api-openapi.yml
  format: yaml
  label: Atlas Orders API
  slug: atlas-kitchen-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-orders-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: atlas.kitchen
  spf: true
hosts:
- cert_expires: Feb 28 02:44:54 2027 GMT
  host: atlas.kitchen
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 13:38:46 2027 GMT
  host: help.atlas.kitchen
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  4 16:15:16 2027 GMT
  host: api.atlas.kitchen
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Atlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atlas, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Atlas
provider_slug: atlas-kitchen
slug: atlas-kitchen-domain-security
source_filename: atlas-kitchen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atlas.kitchen\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 02:44:54 2027 GMT\n  hsts: false\n- host: help.atlas.kitchen\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 13:38:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.atlas.kitchen\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 16:15:16 2027 GMT\n  hsts: null\ndomains:\n- domain: atlas.kitchen\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atlas-kitchen/security/atlas-kitchen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Restaurant
- Point-of-Sale
- Online Ordering
- Food and Beverage
- Loyalty
- Webhook
- Singapore
---
