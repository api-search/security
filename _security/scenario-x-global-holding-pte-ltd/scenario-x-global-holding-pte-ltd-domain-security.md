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
  domain: scenario-x.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 01:05:59 2027 GMT
  host: scenario-x.ai
  hsts: true
  hsts_max_age: 16000000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SCENARIO-X GLOBAL HOLDING Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SCENARIO-X GLOBAL HOLDING, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SCENARIO-X GLOBAL HOLDING
provider_slug: scenario-x-global-holding-pte-ltd
slug: scenario-x-global-holding-pte-ltd-domain-security
source_filename: scenario-x-global-holding-pte-ltd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scenario-x.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 01:05:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\ndomains:\n- domain: scenario-x.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scenario-x-global-holding-pte-ltd/security/scenario-x-global-holding-pte-ltd-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Financial Services
- Risk Management
- Stress Testing
- RegTech
- Quantum Computing
- Fintech
---
