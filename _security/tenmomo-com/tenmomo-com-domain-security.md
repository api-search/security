---
api_specs:
- filename: tenmomo-com-activate-api-openapi.yml
  format: yaml
  label: Tenmomo Activate API
  slug: tenmomo-com-activate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenmomo-com/openapi/tenmomo-com-activate-api-openapi.yml
- filename: tenmomo-com-categories-api-openapi.yml
  format: yaml
  label: Tenmomo Categories API
  slug: tenmomo-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenmomo-com/openapi/tenmomo-com-categories-api-openapi.yml
- filename: tenmomo-com-deals-api-openapi.yml
  format: yaml
  label: Tenmomo Deals API
  slug: tenmomo-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenmomo-com/openapi/tenmomo-com-deals-api-openapi.yml
- filename: tenmomo-com-stores-api-openapi.yml
  format: yaml
  label: Tenmomo Stores API
  slug: tenmomo-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenmomo-com/openapi/tenmomo-com-stores-api-openapi.yml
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
  domain: tenmomo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 26 01:22:44 2027 GMT
  host: tenmomo.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tenmomo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tenmomo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tenmomo
provider_slug: tenmomo-com
slug: tenmomo-com-domain-security
source_filename: tenmomo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tenmomo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 01:22:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tenmomo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenmomo-com/security/tenmomo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cashback
- Coupons
- Shopping
- Deals
- E-Commerce
---
