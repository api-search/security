---
api_specs:
- filename: booqable-availability-api-openapi.yml
  format: yaml
  label: Booqable Availability API
  slug: booqable-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-availability-api-openapi.yml
- filename: booqable-bundles-collections-api-openapi.yml
  format: yaml
  label: Booqable Bundles & Collections API
  slug: booqable-bundles-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-bundles-collections-api-openapi.yml
- filename: booqable-customers-api-openapi.yml
  format: yaml
  label: Booqable Customers API
  slug: booqable-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-customers-api-openapi.yml
- filename: booqable-documents-api-openapi.yml
  format: yaml
  label: Booqable Documents API
  slug: booqable-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-documents-api-openapi.yml
- filename: booqable-order-fulfillment-api-openapi.yml
  format: yaml
  label: Booqable Order Fulfillment API
  slug: booqable-order-fulfillment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-order-fulfillment-api-openapi.yml
- filename: booqable-orders-api-openapi.yml
  format: yaml
  label: Booqable Orders API
  slug: booqable-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-orders-api-openapi.yml
- filename: booqable-product-groups-api-openapi.yml
  format: yaml
  label: Booqable Product Groups API
  slug: booqable-product-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-product-groups-api-openapi.yml
- filename: booqable-products-api-openapi.yml
  format: yaml
  label: Booqable Products API
  slug: booqable-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-products-api-openapi.yml
- filename: booqable-settings-api-openapi.yml
  format: yaml
  label: Booqable Settings API
  slug: booqable-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-settings-api-openapi.yml
- filename: booqable-stock-items-api-openapi.yml
  format: yaml
  label: Booqable Stock Items API
  slug: booqable-stock-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-stock-items-api-openapi.yml
- filename: booqable-webhooks-api-openapi.yml
  format: yaml
  label: Booqable Webhooks API
  slug: booqable-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booqable/openapi/booqable-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: booqable.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 10:21:15 2027 GMT
  host: booqable.com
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
- cert_expires: Feb 12 08:28:49 2027 GMT
  host: developers.booqable.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Booqable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Booqable, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Booqable
provider_slug: booqable
slug: booqable-domain-security
source_filename: booqable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: booqable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:21:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.booqable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 08:28:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: booqable.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/booqable/security/booqable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Rental Management
- Inventory
- Equipment Rental
- Booking
- Order
- E-Commerce
- JSON:API
---
