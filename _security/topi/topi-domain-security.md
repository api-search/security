---
api_specs:
- filename: topi-catalog-api-openapi.yml
  format: yaml
  label: Topi Catalog API
  slug: topi-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topi/openapi/topi-catalog-api-openapi.yml
- filename: topi-offer-api-openapi.yml
  format: yaml
  label: Topi Offer API
  slug: topi-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topi/openapi/topi-offer-api-openapi.yml
- filename: topi-order-api-openapi.yml
  format: yaml
  label: Topi Order API
  slug: topi-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topi/openapi/topi-order-api-openapi.yml
- filename: topi-shipment-api-openapi.yml
  format: yaml
  label: Topi Shipment API
  slug: topi-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topi/openapi/topi-shipment-api-openapi.yml
- filename: topi-shipping-method-api-openapi.yml
  format: yaml
  label: Topi Shipping Method API
  slug: topi-shipping-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topi/openapi/topi-shipping-method-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: topi.eu
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Jan 26 16:26:40 2027 GMT
  host: www.topi.eu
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
- cert_expires: Jan 18 22:58:47 2027 GMT
  host: developer.topi.eu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:13:00 2027 GMT
  host: seller-api.topi.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Topi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Topi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Topi
provider_slug: topi
slug: topi-domain-security
source_filename: topi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.topi.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:26:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.topi.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 22:58:47 2027 GMT\n  hsts: false\n- host: seller-api.topi.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:13:00 2027 GMT\n  hsts: null\ndomains:\n- domain: topi.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n \
  \ dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/topi/security/topi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Hardware as a Service
- Rentals
- Embedded Finance
- B2B Payments
- Financing
- Checkout
- Germany
---
