---
api_specs:
- filename: 3dsecure-io-openapi-generated.yml
  format: yaml
  label: 3dsecure.io 3-D Secure Server (3DSS) API
  slug: 3d-secure-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dsecure-io/openapi/_ae-authored/3dsecure-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 3dsecure.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Mar 22 22:13:48 2027 GMT
  host: 3dsecure.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 3dsecure.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3dsecure.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 3dsecure.io
provider_slug: 3dsecure-io
slug: 3dsecure-io-domain-security
source_filename: 3dsecure-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 3dsecure.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 22:13:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 3dsecure.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/3dsecure-io/security/3dsecure-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Payments
- 3-D Secure
- Authentication
- Fraud Prevention
- Cards
- EMVCo
---
