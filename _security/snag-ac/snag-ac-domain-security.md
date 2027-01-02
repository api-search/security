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
  dnssec: true
  dnssec_validated: true
  domain: snag.ac
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 05:57:19 2027 GMT
  host: snag.ac
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 02:23:36 2027 GMT
  host: dev.snag.ac
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Snag Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snag, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Snag
provider_slug: snag-ac
slug: snag-ac-domain-security
source_filename: snag-ac-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snag.ac\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 05:57:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: dev.snag.ac\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:23:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: snag.ac\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snag-ac/security/snag-ac-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Bug Capture
- Developer Tools
- Artificial Intelligence
- Software-as-a-Service
---
