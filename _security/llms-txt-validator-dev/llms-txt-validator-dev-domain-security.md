---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: llms-txt-validator.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 08:17:07 2027 GMT
  host: llms-txt-validator.dev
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
name: llms.txt Validator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for llms.txt Validator, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: llms.txt Validator
provider_slug: llms-txt-validator-dev
slug: llms-txt-validator-dev-domain-security
source_filename: llms-txt-validator-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: llms-txt-validator.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:17:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: llms-txt-validator.dev\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/llms-txt-validator-dev/security/llms-txt-validator-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Validator
- AI Assistant
- SEO
- SEO Tools
- Markdown
- Link Checker
---
