---
api_specs:
- filename: aveiro-app-openapi-generated.yml
  format: yaml
  label: Aveiro API
  slug: aveiro-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aveiro-app/openapi/_ae-authored/aveiro-app-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aveiro.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 13:39:21 2027 GMT
  host: www.aveiro.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 13:39:21 2027 GMT
  host: api.aveiro.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 13:39:21 2027 GMT
  host: help.aveiro.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aveiro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aveiro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Aveiro
provider_slug: aveiro-app
slug: aveiro-app-domain-security
source_filename: aveiro-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aveiro.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 13:39:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.aveiro.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 13:39:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.aveiro.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 13:39:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aveiro.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aveiro-app/security/aveiro-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- No-Code
- Publishing
- Templates
- Artificial Intelligence
---
