---
api_specs:
- filename: hackle-io-openapi-generated.yml
  format: yaml
  label: Hackle API
  slug: hackle-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackle-io/openapi/_ae-authored/hackle-io-openapi-generated.yml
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
  domain: hackle.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: hackle.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 07:24:29 2027 GMT
  host: docs.hackle.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 00:23:47 2027 GMT
  host: api.hackle.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hackle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hackle, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hackle
provider_slug: hackle-io
slug: hackle-io-domain-security
source_filename: hackle-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hackle.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: false\n- host: docs.hackle.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 07:24:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hackle.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 00:23:47 2027 GMT\n  hsts: null\ndomains:\n- domain: hackle.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hackle-io/security/hackle-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- A/B Testing
- Feature Management
- Remote Config
- Data Analytics
- CRM Marketing
- Funnel Analysis
---
