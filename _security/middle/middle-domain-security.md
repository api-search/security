---
api_specs:
- filename: middle-openapi-generated.yml
  format: yaml
  label: Middle API
  slug: middle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/middle/openapi/_ae-authored/middle-openapi-generated.yml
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
  domain: middle.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 22:53:10 2027 GMT
  host: middle.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 05:06:15 2027 GMT
  host: docs.middle.app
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
- host: test.middle.app
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Middle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Middle, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Middle
provider_slug: middle
slug: middle-domain-security
source_filename: middle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: middle.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:53:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.middle.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 05:06:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: test.middle.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: middle.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/middle/security/middle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Integration Platform
- iPaaS
- Data Integration
---
