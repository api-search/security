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
  domain: uni-tuebingen.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Apr 29 10:11:51 2027 GMT
  host: uni-tuebingen.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: fdat.uni-tuebingen.de
  https: false
  https_record:
    present: false
- host: publikationen.uni-tuebingen.de
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Tübingen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Tübingen, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Tübingen
provider_slug: university-of-tubingen
slug: university-of-tubingen-domain-security
source_filename: university-of-tubingen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uni-tuebingen.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 10:11:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fdat.uni-tuebingen.de\n  https_record:\n    present: false\n  https: false\n- host: publikationen.uni-tuebingen.de\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: uni-tuebingen.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - cisco\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-tubingen/security/university-of-tubingen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Germany
- Research
- Research Data
- Research Repository
- Open Access
- OAI-PMH
- Identity Federation
- Library
- DataCite
---
