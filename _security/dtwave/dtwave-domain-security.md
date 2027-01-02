---
description: ''
domains:
- bimi: false
  caa:
  - idz5hlktbuogkyr2f3hboczaa2hn4qlf.yundunwaf4.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dtwave.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: www.dtwave.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dtwave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dtwave, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Dtwave
provider_slug: dtwave
slug: dtwave-domain-security
source_filename: dtwave-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dtwave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dtwave.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - idz5hlktbuogkyr2f3hboczaa2hn4qlf.yundunwaf4.com.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dtwave/security/dtwave-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Artificial Intelligence
- Data Platform
- Enterprise
- Intelligent Agents
- Cloud
---
