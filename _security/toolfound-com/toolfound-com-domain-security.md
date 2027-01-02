---
api_specs:
- filename: toolfound-com-openapi-generated.yml
  format: yaml
  label: Toolfound API
  slug: toolfound-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolfound-com/openapi/_ae-authored/toolfound-com-openapi-generated.yml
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
  domain: toolfound.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 03:37:34 2027 GMT
  host: toolfound.com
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
name: Toolfound Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toolfound, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Toolfound
provider_slug: toolfound-com
slug: toolfound-com-domain-security
source_filename: toolfound-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolfound.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:37:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: toolfound.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolfound-com/security/toolfound-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Launch Platform
- Software-as-a-Service
- Developer Tools
- Directory
- Startups
---
