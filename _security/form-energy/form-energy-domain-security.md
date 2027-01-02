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
  domain: formenergy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  1 11:40:00 2027 GMT
  host: formenergy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Form Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Form Energy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Form Energy
provider_slug: form-energy
slug: form-energy-domain-security
source_filename: form-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: formenergy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 11:40:00 2027 GMT\n  hsts: false\ndomains:\n- domain: formenergy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/form-energy/security/form-energy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy Storage
- Long Duration Energy Storage
- Iron-Air Battery
- Battery Storage
- Grid Reliability
- Renewable Energy
- Utility Scale
- Multi-Day Storage
- Grid Modeling
- Clean Energy
- Manufacturing
- West Virginia
---
