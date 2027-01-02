---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eisgroup.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - microsoft
  - openai
hosts:
- cert_expires: Mar  7 09:26:15 2027 GMT
  host: www.eisgroup.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EIS Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EIS Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EIS Group
provider_slug: eis-group
slug: eis-group-domain-security
source_filename: eis-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eisgroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:26:15 2027 GMT\n  hsts: false\ndomains:\n- domain: eisgroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eis-group/security/eis-group-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Insurance
- United States
- Core Systems
- Policy Administration
- Claims
- Billing
- Underwriting
- Property and Casualty
- Life Insurance
- Employee Benefits
- Insurtech
- ACORD
---
