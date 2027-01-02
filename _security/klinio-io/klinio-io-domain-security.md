---
api_specs:
- filename: klinio-io-account-api-openapi.yml
  format: yaml
  label: Klinio Account API
  slug: klinio-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klinio-io/openapi/klinio-io-account-api-openapi.yml
- filename: klinio-io-searches-api-openapi.yml
  format: yaml
  label: Klinio Searches API
  slug: klinio-io-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klinio-io/openapi/klinio-io-searches-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: klinio.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 25 09:20:38 2027 GMT
  host: klinio.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Klinio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klinio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Klinio
provider_slug: klinio-io
slug: klinio-io-domain-security
source_filename: klinio-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: klinio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 09:20:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: klinio.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/klinio-io/security/klinio-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Lead Generation
- Email-Discovery
- Business Intelligence
- Software-as-a-Service
---
