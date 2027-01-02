---
api_specs:
- filename: cobot2-openapi.yml
  format: yaml
  label: Cobot API
  slug: cobot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobot2/openapi/cobot2-openapi.yml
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
  domain: cobot.me
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: May 20 01:09:16 2027 GMT
  host: www.cobot.me
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 20 01:09:16 2027 GMT
  host: dev.cobot.me
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cobot2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cobot2, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cobot2
provider_slug: cobot2
slug: cobot2-domain-security
source_filename: cobot2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cobot.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 01:09:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.cobot.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 01:09:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cobot.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cobot2/security/cobot2-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Co-Working
- Software-as-a-Service
- Management
- Software
- Collaboration
- Company
---
