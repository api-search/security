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
  dnssec_validated: true
  domain: go.jp
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun  4 23:59:59 2027 GMT
  host: www.aist.go.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: National Institute of Advanced Industrial Science & Technology (AIST) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Institute of Advanced Industrial Science & Technology (AIST), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: National Institute of Advanced Industrial Science & Technology (AIST)
provider_slug: national-institute-of-advanced-industrial-science-technology-aist
slug: national-institute-of-advanced-industrial-science-technology-aist-domain-security
source_filename: national-institute-of-advanced-industrial-science-technology-aist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aist.go.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: go.jp\n  dnssec: false\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-institute-of-advanced-industrial-science-technology-aist/security/national-institute-of-advanced-industrial-science-technology-aist-domain-security.yml
summary_line: TLSv1.3
tags:
- Research
- Technology
- Japan
- Public
- institute
- Innovation
---
