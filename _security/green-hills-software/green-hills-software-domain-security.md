---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ghs.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - docusign
hosts:
- cert_expires: Feb 13 09:40:48 2027 GMT
  host: www.ghs.com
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
name: Green Hills Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Green Hills Software, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Green Hills Software
provider_slug: green-hills-software
slug: green-hills-software-domain-security
source_filename: green-hills-software-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ghs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:40:48 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\ndomains:\n- domain: ghs.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - docusign\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/green-hills-software/security/green-hills-software-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Embedded Systems
- Real-Time Operating Systems
- RTOS
- Compilers
- Developer Tools
- Debugging
- Virtualization
- Safety Critical
- Automotive
- Aerospace and Defense
- Cybersecurity
---
