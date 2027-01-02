---
api_specs:
- filename: metrilo-category-api-openapi.yml
  format: yaml
  label: Metrilo Category API
  slug: metrilo-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metrilo/openapi/metrilo-category-api-openapi.yml
- filename: metrilo-customer-api-openapi.yml
  format: yaml
  label: Metrilo Customer API
  slug: metrilo-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metrilo/openapi/metrilo-customer-api-openapi.yml
- filename: metrilo-order-api-openapi.yml
  format: yaml
  label: Metrilo Order API
  slug: metrilo-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metrilo/openapi/metrilo-order-api-openapi.yml
- filename: metrilo-product-api-openapi.yml
  format: yaml
  label: Metrilo Product API
  slug: metrilo-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metrilo/openapi/metrilo-product-api-openapi.yml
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
  domain: metrilo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mtrl.me
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 04:29:25 2027 GMT
  host: www.metrilo.com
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
- cert_expires: Mar  5 04:19:38 2027 GMT
  host: trk.mtrl.me
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Metrilo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metrilo, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Metrilo
provider_slug: metrilo
slug: metrilo-domain-security
source_filename: metrilo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.metrilo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:29:25 2027 GMT\n  hsts: false\n- host: trk.mtrl.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:19:38 2027 GMT\n  hsts: null\ndomains:\n- domain: metrilo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mtrl.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metrilo/security/metrilo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- Analytics
- CRM
- Email Marketing
- Customer Retention
- Tracking
- Marketing
---
