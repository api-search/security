---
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
  domain: skience.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  7 23:31:51 2027 GMT
  host: www.skience.com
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
name: Skience (The Athene Group) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skience (The Athene Group), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Skience (The Athene Group)
provider_slug: skience-the-athene-group
slug: skience-the-athene-group-domain-security
source_filename: skience-the-athene-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.skience.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:31:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: skience.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skience-the-athene-group/security/skience-the-athene-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Wealth Management
- Financial Services
- WealthTech
- Salesforce
- Onboarding
- Account Opening
- Data Management
- Software-as-a-Service
---
