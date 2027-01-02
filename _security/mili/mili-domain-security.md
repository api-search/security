---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getmili.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - openai
  - twilio
  - zoom
hosts:
- cert_expires: Feb  3 23:04:17 2027 GMT
  host: getmili.ai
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
name: Mili Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mili, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mili
provider_slug: mili
slug: mili-domain-security
source_filename: mili-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getmili.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:04:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getmili.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - twilio\n  - zoom\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mili/security/mili-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Wealth Advisor
- Automation
- Fintech
---
