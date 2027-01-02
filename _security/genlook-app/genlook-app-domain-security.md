---
api_specs:
- filename: genlook-app-tryon-openapi-generated.yml
  format: yaml
  label: Genlook tryon API
  slug: tryon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlook-app/openapi/_ae-authored/genlook-app-tryon-openapi-generated.yml
- filename: genlook-app-virtual-tryon-openapi-generated.yml
  format: yaml
  label: Genlook virtual tryon API
  slug: virtual-tryon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlook-app/openapi/_ae-authored/genlook-app-virtual-tryon-openapi-generated.yml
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
  domain: genlook.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 26 07:41:09 2027 GMT
  host: genlook.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 13:31:36 2027 GMT
  host: demo.genlook.app
  hsts: true
  hsts_max_age: 7889238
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
- cert_expires: Feb  9 16:55:57 2027 GMT
  host: api.genlook.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Genlook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genlook, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Genlook
provider_slug: genlook-app
slug: genlook-app-domain-security
source_filename: genlook-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genlook.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:41:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: demo.genlook.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:31:36 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: api.genlook.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:55:57 2027 GMT\n  hsts: null\ndomains:\n- domain: genlook.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genlook-app/security/genlook-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- E-Commerce
- Virtual Try-On
- Fashion Tech
- Software-as-a-Service
---
