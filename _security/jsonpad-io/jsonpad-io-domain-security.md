---
api_specs:
- filename: jsonpad-io-openapi-generated.yml
  format: yaml
  label: jsonpad-io API
  slug: jsonpad-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonpad-io/openapi/_ae-authored/jsonpad-io-openapi-generated.yml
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
  domain: jsonpad.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: jsonpad.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 11:15:36 2027 GMT
  host: api.jsonpad.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: jsonpad-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for jsonpad-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: jsonpad-io
provider_slug: jsonpad-io
slug: jsonpad-io-domain-security
source_filename: jsonpad-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jsonpad.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.jsonpad.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:15:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jsonpad.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jsonpad-io/security/jsonpad-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- JSON Storage
- REST API
- No-Code Backend
- Real-time Updates
- Versioning
---
