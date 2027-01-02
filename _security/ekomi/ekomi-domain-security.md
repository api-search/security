---
api_specs:
- filename: ekomi-openapi-generated.yml
  format: yaml
  label: eKomi API
  slug: ekomi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekomi/openapi/_ae-authored/ekomi-openapi-generated.yml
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
  domain: ekomi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 11 06:20:07 2027 GMT
  host: www.ekomi.com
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
name: eKomi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for eKomi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: eKomi
provider_slug: ekomi
slug: ekomi-domain-security
source_filename: ekomi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ekomi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 06:20:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ekomi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ekomi/security/ekomi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Reviews
- Customer Feedback
- Trust
- Software-as-a-Service
---
