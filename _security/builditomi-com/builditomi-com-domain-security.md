---
api_specs:
- filename: builditomi-com-openapi-generated.yml
  format: yaml
  label: BuildItOmi API
  slug: builditomi-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builditomi-com/openapi/_ae-authored/builditomi-com-openapi-generated.yml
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
  domain: builditomi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 23:41:50 2027 GMT
  host: builditomi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:23:29 2027 GMT
  host: help.builditomi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:23:29 2027 GMT
  host: cli.builditomi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BuildItOmi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuildItOmi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BuildItOmi
provider_slug: builditomi-com
slug: builditomi-com-domain-security
source_filename: builditomi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: builditomi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:41:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.builditomi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:23:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cli.builditomi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:23:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: builditomi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/builditomi-com/security/builditomi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- App Builder
- AI Gateway
- Usage Credits
- Low-Code
- Generative AI
- Automation
---
