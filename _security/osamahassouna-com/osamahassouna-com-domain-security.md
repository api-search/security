---
api_specs:
- filename: osamahassouna-com-openapi-generated.yml
  format: yaml
  label: Osama Hassouna API
  slug: osamahassouna-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osamahassouna-com/openapi/_ae-authored/osamahassouna-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: osamahassouna.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 17:02:39 2027 GMT
  host: osamahassouna.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 17:02:39 2027 GMT
  host: docs.osamahassouna.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Osama Hassouna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Osama Hassouna, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Osama Hassouna
provider_slug: osamahassouna-com
slug: osamahassouna-com-domain-security
source_filename: osamahassouna-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: osamahassouna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:02:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.osamahassouna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:02:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: osamahassouna.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/osamahassouna-com/security/osamahassouna-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- UI Engineering
- Design Systems
- Open Source
- Saudi Arabia
- Egypt
---
