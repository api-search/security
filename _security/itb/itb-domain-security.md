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
  dnssec: true
  dnssec_validated: true
  domain: itb.ac.id
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
hosts:
- cert_expires: Apr  4 08:43:04 2027 GMT
  host: itb.ac.id
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: login.itb.ac.id
  https: false
  https_record:
    present: false
- cert_expires: Apr  4 08:43:04 2027 GMT
  host: journals.itb.ac.id
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bandung Institute of Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bandung Institute of Technology, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Bandung Institute of Technology
provider_slug: itb
slug: itb-domain-security
source_filename: itb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: itb.ac.id\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 08:43:04 2027 GMT\n  hsts: null\n- host: login.itb.ac.id\n  https_record:\n    present: false\n  https: false\n- host: journals.itb.ac.id\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 08:43:04 2027 GMT\n  hsts: false\ndomains:\n- domain: itb.ac.id\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itb/security/itb-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Institute of Technology
- Research
- Indonesia
- Southeast Asia
- Authentication
- SSO
- Scholarly Publishing
- OAI-PMH
- Digital Library
- Research Repository
- Identity Federation
---
