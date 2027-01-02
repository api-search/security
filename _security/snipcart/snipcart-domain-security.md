---
api_specs:
- filename: snipcart-customers-api-openapi.yml
  format: yaml
  label: Snipcart Customers API
  slug: snipcart-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipcart/openapi/snipcart-customers-api-openapi.yml
- filename: snipcart-discounts-api-openapi.yml
  format: yaml
  label: Snipcart Discounts API
  slug: snipcart-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipcart/openapi/snipcart-discounts-api-openapi.yml
- filename: snipcart-domains-api-openapi.yml
  format: yaml
  label: Snipcart Domains API
  slug: snipcart-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipcart/openapi/snipcart-domains-api-openapi.yml
- filename: snipcart-notifications-api-openapi.yml
  format: yaml
  label: Snipcart Notifications API
  slug: snipcart-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipcart/openapi/snipcart-notifications-api-openapi.yml
- filename: snipcart-orders-api-openapi.yml
  format: yaml
  label: Snipcart Orders API
  slug: snipcart-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipcart/openapi/snipcart-orders-api-openapi.yml
- filename: snipcart-products-api-openapi.yml
  format: yaml
  label: Snipcart Products API
  slug: snipcart-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipcart/openapi/snipcart-products-api-openapi.yml
- filename: snipcart-refunds-api-openapi.yml
  format: yaml
  label: Snipcart Refunds API
  slug: snipcart-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipcart/openapi/snipcart-refunds-api-openapi.yml
- filename: snipcart-abandoned-carts-api-openapi.yml
  format: yaml
  label: Snipcart Abandoned Carts API
  slug: snipcart-abandoned-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipcart/openapi/snipcart-abandoned-carts-api-openapi.yml
- filename: snipcart-user-sessions-api-openapi.yml
  format: yaml
  label: Snipcart User Sessions API
  slug: snipcart-user-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipcart/openapi/snipcart-user-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: snipcart.com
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
- cert_expires: Mar  9 15:13:50 2027 GMT
  host: snipcart.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 14:23:42 2027 GMT
  host: docs.snipcart.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: app.snipcart.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Snipcart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snipcart, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Snipcart
provider_slug: snipcart
slug: snipcart-domain-security
source_filename: snipcart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snipcart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 15:13:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.snipcart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:23:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.snipcart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: snipcart.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snipcart/security/snipcart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Shopping Cart
- Order
- Product
- Payments
- Webhook
- Headless Commerce
- JAMstack
---
