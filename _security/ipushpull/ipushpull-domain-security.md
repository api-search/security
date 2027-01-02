---
api_specs:
- filename: ipushpull-openapi-generated.yml
  format: yaml
  label: Ipushpull API
  slug: ipushpull-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipushpull/openapi/_ae-authored/ipushpull-openapi-generated.yml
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
  domain: ipushpull.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Feb 18 01:02:12 2027 GMT
  host: ipushpull.com
  hsts: true
  hsts_max_age: 3628800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 19:34:15 2027 GMT
  host: support.ipushpull.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ipushpull Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ipushpull, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ipushpull
provider_slug: ipushpull
slug: ipushpull-domain-security
source_filename: ipushpull-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ipushpull.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:02:12 2027 GMT\n  hsts: true\n  hsts_max_age: 3628800\n- host: support.ipushpull.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:34:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ipushpull.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ipushpull/security/ipushpull-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Data Sharing
- Real-Time
- Automation
---
