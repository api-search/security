---
api_specs:
- filename: duck-hub-com-integrationspublic-api-openapi.yml
  format: yaml
  label: Duckhub Integrations Public API
  slug: duck-hub-com-integrationspublic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duck-hub-com/openapi/duck-hub-com-integrationspublic-api-openapi.yml
- filename: duck-hub-com-open-api-api-openapi.yml
  format: yaml
  label: Duckhub Open API
  slug: duck-hub-com-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duck-hub-com/openapi/duck-hub-com-open-api-api-openapi.yml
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
  domain: duck-hub.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 02:06:47 2027 GMT
  host: www.duck-hub.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 11:51:11 2027 GMT
  host: api.duck-hub.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Duckhub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Duckhub, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Duckhub
provider_slug: duck-hub-com
slug: duck-hub-com-domain-security
source_filename: duck-hub-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.duck-hub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:06:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.duck-hub.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:51:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: duck-hub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duck-hub-com/security/duck-hub-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- QR
- Restaurant
- Software-as-a-Service
- Menus
- Company
---
