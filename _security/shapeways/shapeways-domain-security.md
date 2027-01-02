---
api_specs:
- filename: shapeways-cart-api-openapi.yml
  format: yaml
  label: Shapeways Cart API
  slug: shapeways-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeways/openapi/shapeways-cart-api-openapi.yml
- filename: shapeways-materials-api-openapi.yml
  format: yaml
  label: Shapeways Materials API
  slug: shapeways-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeways/openapi/shapeways-materials-api-openapi.yml
- filename: shapeways-models-api-openapi.yml
  format: yaml
  label: Shapeways Models API
  slug: shapeways-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeways/openapi/shapeways-models-api-openapi.yml
- filename: shapeways-orders-api-openapi.yml
  format: yaml
  label: Shapeways Orders API
  slug: shapeways-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeways/openapi/shapeways-orders-api-openapi.yml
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
  domain: shapeways.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  4 11:43:17 2027 GMT
  host: www.shapeways.com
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
- cert_expires: Feb 19 12:50:26 2027 GMT
  host: developers.shapeways.com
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
- cert_expires: Feb 19 12:50:26 2027 GMT
  host: api.shapeways.com
  hsts: true
  hsts_max_age: 31536000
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
name: Shapeways Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shapeways, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shapeways
provider_slug: shapeways
slug: shapeways-domain-security
source_filename: shapeways-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shapeways.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 11:43:17 2027 GMT\n  hsts: false\n- host: developers.shapeways.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 12:50:26 2027 GMT\n  hsts: null\n- host: api.shapeways.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 12:50:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shapeways.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n\
  \  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shapeways/security/shapeways-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- 3D Printing
- Manufacturing
- Prototyping
- Hardware
- Fulfillment
- E-Commerce
---
