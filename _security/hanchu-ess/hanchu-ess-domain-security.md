---
api_specs:
- filename: hanchu-ess-openapi-generated.yml
  format: yaml
  label: Hanchu ESS API
  slug: hanchu-ess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hanchu-ess/openapi/_ae-authored/hanchu-ess-openapi-generated.yml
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
  domain: hanchuess.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 15:11:52 2027 GMT
  host: hanchuess.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 08:27:16 2027 GMT
  host: docs.hanchuess.com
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
- cert_expires: May 29 23:59:59 2027 GMT
  host: idaas-sandbox.hanchuess.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hanchu ESS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hanchu ESS, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hanchu ESS
provider_slug: hanchu-ess
slug: hanchu-ess-domain-security
source_filename: hanchu-ess-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hanchuess.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 15:11:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.hanchuess.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 08:27:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: idaas-sandbox.hanchuess.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hanchuess.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hanchu-ess/security/hanchu-ess-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Energy
- Storage
- Battery
- Renewables
- Smart Grid
---
