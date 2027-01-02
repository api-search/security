---
api_specs:
- filename: tapcart-development-api-block-templates-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Block Templates API
  slug: tapcart-development-api-block-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-block-templates-api-openapi.yml
- filename: tapcart-development-api-blocks-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Blocks API
  slug: tapcart-development-api-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-blocks-api-openapi.yml
- filename: tapcart-development-api-components-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Components API
  slug: tapcart-development-api-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-components-api-openapi.yml
- filename: tapcart-development-api-dependencies-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Dependencies API
  slug: tapcart-development-api-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-dependencies-api-openapi.yml
- filename: tapcart-development-api-layouts-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Layouts API
  slug: tapcart-development-api-layouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-layouts-api-openapi.yml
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
  domain: tapcart.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 28 16:20:07 2027 GMT
  host: www.tapcart.com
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
- cert_expires: Feb 27 20:03:08 2027 GMT
  host: dev.tapcart.com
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
- cert_expires: Jan 28 10:16:01 2027 GMT
  host: api.tapcart.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tapcart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tapcart, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tapcart
provider_slug: tapcart
slug: tapcart-domain-security
source_filename: tapcart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tapcart.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:20:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.tapcart.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:03:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tapcart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 10:16:01 2027 GMT\n  hsts: null\ndomains:\n- domain: tapcart.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tapcart/security/tapcart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile
- Commerce
- Shopify
- E-Commerce
- Mobile App
- Push Notifications
- Analytics
- Webhook
- Developer Tools
---
