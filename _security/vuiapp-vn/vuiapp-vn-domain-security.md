---
api_specs:
- filename: vuiapp-vn-openapi-generated.yml
  format: yaml
  label: Nano API
  slug: vuiapp-vn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vuiapp-vn/openapi/_ae-authored/vuiapp-vn-openapi-generated.yml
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
  dnssec_validated: false
  domain: vuiapp.vn
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 15:39:03 2027 GMT
  host: vuiapp.vn
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 04:48:15 2027 GMT
  host: api-docs.vuiapp.vn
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
- cert_expires: Jan 31 07:25:26 2027 GMT
  host: auth.sandbox.vuiapp.vn
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nano Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nano, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nano
provider_slug: vuiapp-vn
slug: vuiapp-vn-domain-security
source_filename: vuiapp-vn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vuiapp.vn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:39:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.vuiapp.vn\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 04:48:15 2027 GMT\n  hsts: false\n- host: auth.sandbox.vuiapp.vn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 07:25:26 2027 GMT\n  hsts: null\ndomains:\n- domain: vuiapp.vn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/vuiapp-vn/security/vuiapp-vn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
