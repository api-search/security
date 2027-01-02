---
api_specs:
- filename: meero-asynchronous-api-openapi.yml
  format: yaml
  label: Meero Asynchronous API
  slug: meero-asynchronous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meero/openapi/meero-asynchronous-api-openapi.yml
- filename: meero-feature-api-openapi.yml
  format: yaml
  label: Meero Feature API
  slug: meero-feature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meero/openapi/meero-feature-api-openapi.yml
- filename: meero-synchronous-api-openapi.yml
  format: yaml
  label: Meero Synchronous API
  slug: meero-synchronous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meero/openapi/meero-synchronous-api-openapi.yml
- filename: meero-vehicle-api-openapi.yml
  format: yaml
  label: Meero Vehicle API
  slug: meero-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meero/openapi/meero-vehicle-api-openapi.yml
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
  domain: carcutter.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: car-cutter.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Feb 14 07:56:16 2027 GMT
  host: www.carcutter.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 17 15:53:07 2027 GMT
  host: cloud.car-cutter.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: api.car-cutter.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Meero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meero, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Meero
provider_slug: meero
slug: meero-domain-security
source_filename: meero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.carcutter.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:56:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cloud.car-cutter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 15:53:07 2027 GMT\n  hsts: null\n- host: api.car-cutter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: carcutter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: car-cutter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meero/security/meero-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automotive
- Image
- Artificial Intelligence
- Computer Vision
- Photography
- Media Processing
- E-Commerce
- Vehicle Merchandising
- Company
---
