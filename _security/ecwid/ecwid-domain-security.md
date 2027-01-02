---
api_specs:
- filename: ecwid-categories-api-openapi.yml
  format: yaml
  label: Ecwid by Lightspeed Categories API
  slug: ecwid-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecwid/openapi/ecwid-categories-api-openapi.yml
- filename: ecwid-customers-api-openapi.yml
  format: yaml
  label: Ecwid by Lightspeed Customers API
  slug: ecwid-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecwid/openapi/ecwid-customers-api-openapi.yml
- filename: ecwid-discount-coupons-api-openapi.yml
  format: yaml
  label: Ecwid by Lightspeed Discount Coupons API
  slug: ecwid-discount-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecwid/openapi/ecwid-discount-coupons-api-openapi.yml
- filename: ecwid-orders-api-openapi.yml
  format: yaml
  label: Ecwid by Lightspeed Orders API
  slug: ecwid-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecwid/openapi/ecwid-orders-api-openapi.yml
- filename: ecwid-products-api-openapi.yml
  format: yaml
  label: Ecwid by Lightspeed Products API
  slug: ecwid-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecwid/openapi/ecwid-products-api-openapi.yml
- filename: ecwid-profile-api-openapi.yml
  format: yaml
  label: Ecwid by Lightspeed Profile API
  slug: ecwid-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecwid/openapi/ecwid-profile-api-openapi.yml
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
  domain: ecwid.com
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
  - miro
hosts:
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: www.ecwid.com
  hsts: true
  hsts_max_age: 2628000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: api-docs.ecwid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 22:50:30 2027 GMT
  host: app.ecwid.com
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
name: Ecwid by Lightspeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ecwid by Lightspeed, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ecwid by Lightspeed
provider_slug: ecwid
slug: ecwid-domain-security
source_filename: ecwid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ecwid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2628000\n- host: api-docs.ecwid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.ecwid.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:50:30 2027 GMT\n  hsts: null\ndomains:\n- domain: ecwid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - miro\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecwid/security/ecwid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Online Store
- Storefront
- Retail
- Point-of-Sale
- Multi-Channel Commerce
---
