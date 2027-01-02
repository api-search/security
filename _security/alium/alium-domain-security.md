---
api_specs:
- filename: alium-alium-api-api-openapi.yml
  format: yaml
  label: Alium Alium API
  slug: alium-alium-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alium/openapi/alium-alium-api-api-openapi.yml
- filename: alium-vendors-api-openapi.yml
  format: yaml
  label: Alium Vendors API
  slug: alium-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alium/openapi/alium-vendors-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alium.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 21 07:47:09 2027 GMT
  host: www.alium.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 21 07:47:09 2027 GMT
  host: docs.alium.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 21 07:47:09 2027 GMT
  host: app.alium.io
  hsts: true
  hsts_max_age: 15552000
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
name: Alium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Alium
provider_slug: alium
slug: alium-domain-security
source_filename: alium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:47:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.alium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:47:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: app.alium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:47:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: alium.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alium/security/alium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vendor Research
- Marketing Intelligence
- E-Commerce
- Enterprise tech
---
