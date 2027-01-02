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
  domain: insamo.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Mar 13 21:00:15 2027 GMT
  host: insamo.com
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
name: Insamo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Insamo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Insamo
provider_slug: insamo
slug: insamo-domain-security
source_filename: insamo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: insamo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 21:00:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: insamo.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insamo/security/insamo-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Engineered Biology
- Biotechnology
- Drug Discovery
- Peptides
- Machine Learning
- Therapeutics
---
