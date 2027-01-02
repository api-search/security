---
api_specs:
- filename: leadrecorder-com-openapi-generated.yml
  format: yaml
  label: Lead Recorder API
  slug: leadrecorder-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadrecorder-com/openapi/_ae-authored/leadrecorder-com-openapi-generated.yml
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
  domain: leadrecorder.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
hosts:
- cert_expires: Feb  1 04:07:24 2027 GMT
  host: leadrecorder.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 15:42:49 2027 GMT
  host: www.leadrecorder.com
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
name: Lead Recorder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lead Recorder, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lead Recorder
provider_slug: leadrecorder-com
slug: leadrecorder-com-domain-security
source_filename: leadrecorder-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leadrecorder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:07:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.leadrecorder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:42:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: leadrecorder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leadrecorder-com/security/leadrecorder-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketing
- Attribution
- Lead Tracking
- Software-as-a-Service
- Analytics
---
