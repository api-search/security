---
api_specs:
- filename: komerce-cost-api-openapi.yml
  format: yaml
  label: Komerce Cost API
  slug: komerce-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komerce/openapi/komerce-cost-api-openapi.yml
- filename: komerce-destinations-api-openapi.yml
  format: yaml
  label: Komerce Destinations API
  slug: komerce-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komerce/openapi/komerce-destinations-api-openapi.yml
- filename: komerce-orders-api-openapi.yml
  format: yaml
  label: Komerce Orders API
  slug: komerce-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komerce/openapi/komerce-orders-api-openapi.yml
- filename: komerce-payments-api-openapi.yml
  format: yaml
  label: Komerce Payments API
  slug: komerce-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komerce/openapi/komerce-payments-api-openapi.yml
- filename: komerce-pickup-api-openapi.yml
  format: yaml
  label: Komerce Pickup API
  slug: komerce-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komerce/openapi/komerce-pickup-api-openapi.yml
- filename: komerce-qris-api-openapi.yml
  format: yaml
  label: Komerce QRIS API
  slug: komerce-qris-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komerce/openapi/komerce-qris-api-openapi.yml
- filename: komerce-tracking-api-openapi.yml
  format: yaml
  label: Komerce Tracking API
  slug: komerce-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komerce/openapi/komerce-tracking-api-openapi.yml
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
  domain: komerce.id
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rajaongkir.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 10 06:17:13 2027 GMT
  host: komerce.id
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 13:21:20 2027 GMT
  host: rajaongkir.com
  hsts: false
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
- cert_expires: Mar 10 06:17:13 2027 GMT
  host: rajaongkir.komerce.id
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Komerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Komerce, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Komerce
provider_slug: komerce
slug: komerce-domain-security
source_filename: komerce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: komerce.id\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:17:13 2027 GMT\n  hsts: false\n- host: rajaongkir.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:21:20 2027 GMT\n  hsts: false\n- host: rajaongkir.komerce.id\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:17:13 2027 GMT\n  hsts: null\ndomains:\n- domain: komerce.id\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rajaongkir.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/komerce/security/komerce-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Shipping
- Logistics
- E-Commerce
- Payments
- QRIS
- Indonesia
- Couriers
- Tracking
- Fulfillment
---
