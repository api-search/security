---
api_specs:
- filename: gordiansoftware-authorization-api-openapi.yml
  format: yaml
  label: Gordiansoftware Authorization API
  slug: gordiansoftware-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-authorization-api-openapi.yml
- filename: gordiansoftware-basket-api-openapi.yml
  format: yaml
  label: Gordiansoftware Basket API
  slug: gordiansoftware-basket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-basket-api-openapi.yml
- filename: gordiansoftware-callbacks-api-openapi.yml
  format: yaml
  label: Gordiansoftware Callbacks API
  slug: gordiansoftware-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-callbacks-api-openapi.yml
- filename: gordiansoftware-cancel-api-openapi.yml
  format: yaml
  label: Gordiansoftware Cancel API
  slug: gordiansoftware-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-cancel-api-openapi.yml
- filename: gordiansoftware-refunds-api-openapi.yml
  format: yaml
  label: Gordiansoftware Refunds API
  slug: gordiansoftware-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-refunds-api-openapi.yml
- filename: gordiansoftware-search-api-openapi.yml
  format: yaml
  label: Gordiansoftware Search API
  slug: gordiansoftware-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-search-api-openapi.yml
- filename: gordiansoftware-trip-api-openapi.yml
  format: yaml
  label: Gordiansoftware Trip API
  slug: gordiansoftware-trip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-trip-api-openapi.yml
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
  domain: gordiansoftware.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - openai
  - postman
hosts:
- cert_expires: Mar  8 03:38:24 2027 GMT
  host: www.gordiansoftware.com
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
- cert_expires: Jan 30 19:57:51 2027 GMT
  host: docs.gordiansoftware.com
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
- cert_expires: Jan 12 15:03:14 2027 GMT
  host: api.gordiansoftware.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gordiansoftware Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gordiansoftware, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gordiansoftware
provider_slug: gordiansoftware
slug: gordiansoftware-domain-security
source_filename: gordiansoftware-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gordiansoftware.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:38:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.gordiansoftware.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:57:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gordiansoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 15:03:14 2027 GMT\n  hsts: null\ndomains:\n- domain: gordiansoftware.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - openai\n \
  \ - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gordiansoftware/security/gordiansoftware-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel Tech
- Airline Ancillaries
- API Platform
- Software-as-a-Service
---
