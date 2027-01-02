---
api_specs:
- filename: llmsmap-me-directory-api-openapi.yml
  format: yaml
  label: llmsmap.me Directory API
  slug: llmsmap-me-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmsmap-me/openapi/llmsmap-me-directory-api-openapi.yml
- filename: llmsmap-me-submissions-api-openapi.yml
  format: yaml
  label: llmsmap.me Submissions API
  slug: llmsmap-me-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmsmap-me/openapi/llmsmap-me-submissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: llmsmap.me
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: llmsmap.ru
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 06:54:09 2027 GMT
  host: llmsmap.me
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 15:26:30 2027 GMT
  host: llmsmap.ru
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
name: llmsmap.me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for llmsmap.me, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: llmsmap.me
provider_slug: llmsmap-me
slug: llmsmap-me-domain-security
source_filename: llmsmap-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: llmsmap.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 06:54:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: llmsmap.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 15:26:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: llmsmap.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: llmsmap.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/llmsmap-me/security/llmsmap-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Directory
- AI Readiness
- llms.txt
- Llms Full.txt
- Generators
- Crawlers
---
