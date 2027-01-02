---
api_specs:
- filename: rebelmouse-openapi-generated.yml
  format: yaml
  label: RebelMouse API
  slug: rebelmouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebelmouse/openapi/_ae-authored/rebelmouse-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rebelmouse.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
hosts:
- cert_expires: Jun 22 09:23:20 2027 GMT
  host: www.rebelmouse.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RebelMouse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RebelMouse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RebelMouse
provider_slug: rebelmouse
slug: rebelmouse-domain-security
source_filename: rebelmouse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rebelmouse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 22 09:23:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rebelmouse.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rebelmouse/security/rebelmouse-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- CMS
- Publishing
- Media
- Content Management
- Digital Publishing
- Websites
---
