---
api_specs:
- filename: parakey2-openapi-generated.yml
  format: yaml
  label: Parakey API
  slug: parakey2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parakey2/openapi/_ae-authored/parakey2-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parakey.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Feb  6 01:42:46 2027 GMT
  host: en.parakey.co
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
name: Parakey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parakey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Parakey
provider_slug: parakey2
slug: parakey2-domain-security
source_filename: parakey2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.parakey.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 01:42:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: parakey.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parakey2/security/parakey2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Access
- Mobile
- Security
- IoT
---
