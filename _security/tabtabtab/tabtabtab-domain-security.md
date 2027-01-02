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
  dnssec_validated: false
  domain: tabtabtab.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 17:18:15 2027 GMT
  host: tabtabtab.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.tabtabtab.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TabTabTab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TabTabTab, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TabTabTab
provider_slug: tabtabtab
slug: tabtabtab-domain-security
source_filename: tabtabtab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tabtabtab.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:18:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tabtabtab.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tabtabtab.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tabtabtab/security/tabtabtab-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Agents
- Artificial Intelligence
- Coding Agents
- Developer Tools
- Automation
- Webhook
- CLI
- DevOps
- Cloud Development Environments
---
