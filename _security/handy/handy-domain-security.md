---
api_specs:
- filename: handy-bookings-api-openapi.yml
  format: yaml
  label: handy Bookings API
  slug: handy-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handy/openapi/handy-bookings-api-openapi.yml
- filename: handy-order-products-api-openapi.yml
  format: yaml
  label: handy Order Products API
  slug: handy-order-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handy/openapi/handy-order-products-api-openapi.yml
- filename: handy-orders-api-openapi.yml
  format: yaml
  label: handy Orders API
  slug: handy-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handy/openapi/handy-orders-api-openapi.yml
- filename: handy-testing-api-openapi.yml
  format: yaml
  label: handy Testing API
  slug: handy-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handy/openapi/handy-testing-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: handy.com
  spf: true
hosts:
- cert_expires: May 19 10:50:34 2027 GMT
  host: www.handy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: partners.services.handy.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Handy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Handy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Handy
provider_slug: handy
slug: handy-domain-security
source_filename: handy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.handy.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 19 10:50:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: partners.services.handy.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: handy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/handy/security/handy-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Home Services
- Marketplace
- Cleaning
- Handyman
- Installations
- On-Demand
- Gig Economy
- Order
- Webhook
- Retail
- Angi
---
