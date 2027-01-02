---
api_specs:
- filename: farmbot-openapi-generated.yml
  format: yaml
  label: Farmbot API
  slug: farmbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmbot/openapi/_ae-authored/farmbot-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: farm.bot
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - globalsign
  - google
hosts:
- cert_expires: Feb 22 16:40:30 2027 GMT
  host: farm.bot
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 19:55:47 2027 GMT
  host: developer.farm.bot
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:16:32 2027 GMT
  host: my.farm.bot
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Farmbot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farmbot, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Farmbot
provider_slug: farmbot
slug: farmbot-domain-security
source_filename: farmbot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: farm.bot\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 16:40:30 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: developer.farm.bot\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 19:55:47 2027 GMT\n  hsts: false\n- host: my.farm.bot\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:16:32 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: farm.bot\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - globalsign\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/farmbot/security/farmbot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- Open Source
- Robotics
- Automation
- Community
---
