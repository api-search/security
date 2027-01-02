---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: germanexam.pro
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Dec 31 05:24:24 2026 GMT
  host: www.germanexam.pro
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
name: GermanExamPro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GermanExamPro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: GermanExamPro
provider_slug: germanexam-pro
slug: germanexam-pro-domain-security
source_filename: germanexam-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.germanexam.pro\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 05:24:24 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: germanexam.pro\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/germanexam-pro/security/germanexam-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Language Learning
- Artificial Intelligence
- Exam Preparation
- German
---
