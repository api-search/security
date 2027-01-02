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
  domain: umd.edu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
hosts:
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: geog.umd.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 07:35:24 2027 GMT
  host: blog.umd.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: University of Maryland Dept. of Geographical Sciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Maryland Dept. of Geographical Sciences, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Maryland Dept. of Geographical Sciences
provider_slug: university-of-maryland-dept-of-geographical-sciences
slug: university-of-maryland-dept-of-geographical-sciences-domain-security
source_filename: university-of-maryland-dept-of-geographical-sciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geog.umd.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: false\n- host: blog.umd.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:35:24 2027 GMT\n  hsts: false\ndomains:\n- domain: umd.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-maryland-dept-of-geographical-sciences/security/university-of-maryland-dept-of-geographical-sciences-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- Geography
- Research
- GIS
- Remote Sensing
---
