---
description: ''
domains:
- bimi: false
  caa:
  - ;; connection timed out; no servers could be reached
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nih.gov
  mta_sts: false
  mx: 8
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 19:22:52 2027 GMT
  host: www.nimh.nih.gov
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
name: National Institute of Mental Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Institute of Mental Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: National Institute of Mental Health
provider_slug: national-institute-of-mental-health
slug: national-institute-of-mental-health-domain-security
source_filename: national-institute-of-mental-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nimh.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:22:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nih.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: false\n  txt_verifications: []\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-institute-of-mental-health/security/national-institute-of-mental-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Federal Government
- Health
- Mental Health
- Research
---
