---
api_specs:
- filename: dietlyapi-foods-api-openapi.yml
  format: yaml
  label: DietlyAPI Foods API
  slug: dietlyapi-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dietlyapi/openapi/dietlyapi-foods-api-openapi.yml
- filename: dietlyapi-meta-api-openapi.yml
  format: yaml
  label: DietlyAPI Meta API
  slug: dietlyapi-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dietlyapi/openapi/dietlyapi-meta-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getdietly.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 00:38:00 2027 GMT
  host: getdietly.com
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
- cert_expires: Mar  7 00:38:00 2027 GMT
  host: www.getdietly.com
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
- cert_expires: Mar  7 00:38:00 2027 GMT
  host: api.getdietly.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DietlyAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DietlyAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: DietlyAPI
provider_slug: dietlyapi
slug: dietlyapi-domain-security
source_filename: dietlyapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getdietly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:38:00 2027 GMT\n  hsts: null\n- host: www.getdietly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:38:00 2027 GMT\n  hsts: null\n- host: api.getdietly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:38:00 2027 GMT\n  hsts: null\ndomains:\n- domain: getdietly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dietlyapi/security/dietlyapi-domain-security.yml
summary_line: TLSv1.3
tags:
- Food
- Nutrition
- Barcodes
- Open Food Facts
- Health
- Open Data
---
