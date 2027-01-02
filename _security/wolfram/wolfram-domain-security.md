---
api_specs:
- filename: wolfram-openapi-generated.yml
  format: yaml
  label: Wolfram Research API
  slug: wolfram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolfram/openapi/_ae-authored/wolfram-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wolfram.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Apr 10 16:13:44 2027 GMT
  host: wolfram.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 16:13:44 2027 GMT
  host: www.wolfram.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 16:13:44 2027 GMT
  host: services.wolfram.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wolfram Research Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wolfram Research, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wolfram Research
provider_slug: wolfram
slug: wolfram-domain-security
source_filename: wolfram-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wolfram.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 16:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.wolfram.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 16:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: services.wolfram.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 16:13:44 2027 GMT\n  hsts: null\ndomains:\n- domain: wolfram.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/wolfram/security/wolfram-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Computational
- Mathematics
- Cloud
---
