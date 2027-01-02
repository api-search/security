---
api_specs:
- filename: 99-minutos-coverage-api-openapi.yml
  format: yaml
  label: 99 Minutos Coverage API
  slug: 99-minutos-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99-minutos/openapi/99-minutos-coverage-api-openapi.yml
- filename: 99-minutos-documents-api-openapi.yml
  format: yaml
  label: 99 Minutos Documents API
  slug: 99-minutos-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99-minutos/openapi/99-minutos-documents-api-openapi.yml
- filename: 99-minutos-locations-api-openapi.yml
  format: yaml
  label: 99 Minutos Locations API
  slug: 99-minutos-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99-minutos/openapi/99-minutos-locations-api-openapi.yml
- filename: 99-minutos-orders-api-openapi.yml
  format: yaml
  label: 99 Minutos Orders API
  slug: 99-minutos-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99-minutos/openapi/99-minutos-orders-api-openapi.yml
- filename: 99-minutos-shipments-api-openapi.yml
  format: yaml
  label: 99 Minutos Shipments API
  slug: 99-minutos-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99-minutos/openapi/99-minutos-shipments-api-openapi.yml
- filename: 99-minutos-shipping-rates-api-openapi.yml
  format: yaml
  label: 99 Minutos Shipping Rates API
  slug: 99-minutos-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99-minutos/openapi/99-minutos-shipping-rates-api-openapi.yml
- filename: 99-minutos-super-geocoding-api-openapi.yml
  format: yaml
  label: 99 Minutos Super Geocoding API
  slug: 99-minutos-super-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99-minutos/openapi/99-minutos-super-geocoding-api-openapi.yml
- filename: 99-minutos-webhooks-api-openapi.yml
  format: yaml
  label: 99 Minutos Webhooks API
  slug: 99-minutos-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99-minutos/openapi/99-minutos-webhooks-api-openapi.yml
- filename: 99-minutos-oauth-api-openapi.yml
  format: yaml
  label: 99 Minutos OAUTH API
  slug: 99-minutos-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99-minutos/openapi/99-minutos-oauth-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 99minutos.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - postman
  - slack
hosts:
- cert_expires: Feb 14 20:02:32 2027 GMT
  host: 99minutos.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 03:01:55 2027 GMT
  host: developers.99minutos.com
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
- cert_expires: Feb 15 16:30:42 2027 GMT
  host: delivery.99minutos.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 99 Minutos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 99 Minutos, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 99 Minutos
provider_slug: 99-minutos
slug: 99-minutos-domain-security
source_filename: 99-minutos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 99minutos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:02:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.99minutos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 03:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: delivery.99minutos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:30:42 2027 GMT\n  hsts: null\ndomains:\n- domain: 99minutos.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - postman\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/99-minutos/security/99-minutos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Last Mile Delivery
- Shipping
- E-Commerce
- Fulfillment
- Freight
- Tracking
- Webhook
- Latin America
- Mexico
---
