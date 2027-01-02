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
  domain: aub.edu.lb
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: Feb  6 23:39:42 2027 GMT
  host: www.aub.edu.lb
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun  6 12:12:10 2027 GMT
  host: scholarworks.aub.edu.lb
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  6 19:30:25 2027 GMT
  host: servicedesk.aub.edu.lb
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: American University of Beirut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for American University of Beirut, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: American University of Beirut
provider_slug: aub
slug: aub-domain-security
source_filename: aub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aub.edu.lb\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  6 23:39:42 2027 GMT\n  hsts: false\n- host: scholarworks.aub.edu.lb\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  6 12:12:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: servicedesk.aub.edu.lb\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:30:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aub.edu.lb\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/aub/security/aub-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Lebanon
- Middle East
- Private Research University
- Research
- Research Data
- Open Access
- Library
- Institutional Repository
- Identity Federation
- LMS
---
