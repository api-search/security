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
  domain: ucar.edu
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
hosts:
- cert_expires: Feb  5 21:36:08 2027 GMT
  host: www.ucar.edu
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: University Corporation for Atmospheric Research (UCAR) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University Corporation for Atmospheric Research (UCAR), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University Corporation for Atmospheric Research (UCAR)
provider_slug: university-corporation-for-atmospheric-research-ucar
slug: university-corporation-for-atmospheric-research-ucar-domain-security
source_filename: university-corporation-for-atmospheric-research-ucar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ucar.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 21:36:08 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\ndomains:\n- domain: ucar.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-corporation-for-atmospheric-research-ucar/security/university-corporation-for-atmospheric-research-ucar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Research
- Atmospheric Science
- Education
- Non-Profit
---
