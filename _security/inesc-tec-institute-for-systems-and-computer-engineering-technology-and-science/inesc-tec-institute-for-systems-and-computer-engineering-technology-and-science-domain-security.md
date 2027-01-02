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
  domain: inesctec.pt
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jun 11 11:23:48 2027 GMT
  host: www.inesctec.pt
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: INESC TEC - Institute for Systems and Computer Engineering, Technology and Science Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for INESC TEC - Institute for Systems and Computer Engineering, Technology and Science, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: INESC TEC - Institute for Systems and Computer Engineering, Technology and Science
provider_slug: inesc-tec-institute-for-systems-and-computer-engineering-technology-and-science
slug: inesc-tec-institute-for-systems-and-computer-engineering-technology-and-science-domain-security
source_filename: inesc-tec-institute-for-systems-and-computer-engineering-technology-and-science-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inesctec.pt\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 11:23:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: inesctec.pt\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inesc-tec-institute-for-systems-and-computer-engineering-technology-and-science/security/inesc-tec-institute-for-systems-and-computer-engineering-technology-and-science-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Research
- Technology
- Engineering
- Innovation
---
