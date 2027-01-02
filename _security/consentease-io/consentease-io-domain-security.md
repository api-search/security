---
api_specs:
- filename: consentease-io-openapi-generated.yml
  format: yaml
  label: ConsentEase API
  slug: consentease-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consentease-io/openapi/_ae-authored/consentease-io-openapi-generated.yml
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
  domain: consentease.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Jan 26 23:45:14 2027 GMT
  host: consentease.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  7 23:32:13 2027 GMT
  host: docs.consentease.io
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
name: ConsentEase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ConsentEase, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: ConsentEase
provider_slug: consentease-io
slug: consentease-io-domain-security
source_filename: consentease-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: consentease.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:45:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.consentease.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 23:32:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: consentease.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/consentease-io/security/consentease-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GDPR
- CCPA
- Cookie Consent
- Small Business
---
