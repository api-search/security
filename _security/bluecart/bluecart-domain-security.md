---
api_specs:
- filename: bluecart-catalogs-api-openapi.yml
  format: yaml
  label: BlueCart Catalogs API
  slug: bluecart-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecart/openapi/bluecart-catalogs-api-openapi.yml
- filename: bluecart-clients-api-openapi.yml
  format: yaml
  label: BlueCart Clients API
  slug: bluecart-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecart/openapi/bluecart-clients-api-openapi.yml
- filename: bluecart-orders-api-openapi.yml
  format: yaml
  label: BlueCart Orders API
  slug: bluecart-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecart/openapi/bluecart-orders-api-openapi.yml
- filename: bluecart-products-api-openapi.yml
  format: yaml
  label: BlueCart Products API
  slug: bluecart-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecart/openapi/bluecart-products-api-openapi.yml
- filename: bluecart-users-api-openapi.yml
  format: yaml
  label: BlueCart Users API
  slug: bluecart-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecart/openapi/bluecart-users-api-openapi.yml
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
  domain: bluecart.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 13:20:55 2027 GMT
  host: www.bluecart.com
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
- cert_expires: Jan 26 21:27:46 2027 GMT
  host: docs.bluecart.com
  hsts: false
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
name: BlueCart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlueCart, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BlueCart
provider_slug: bluecart
slug: bluecart-domain-security
source_filename: bluecart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bluecart.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 13:20:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bluecart.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 21:27:46 2027 GMT\n  hsts: false\ndomains:\n- domain: bluecart.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bluecart/security/bluecart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Procurement
- Wholesale
- Ordering
- Food Distribution
- Hospitality
- E-Commerce
---
