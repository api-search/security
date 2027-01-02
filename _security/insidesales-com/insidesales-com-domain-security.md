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
  dnssec_validated: false
  domain: insidesales.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - google
hosts:
- cert_expires: Jan 26 15:35:21 2027 GMT
  host: www.insidesales.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 04:19:31 2027 GMT
  host: helpcenter.insidesales.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: callrecordings.insidesales.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: InsideSales (XANT / InsideSales.com) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InsideSales (XANT / InsideSales.com), probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: InsideSales (XANT / InsideSales.com)
provider_slug: insidesales-com
slug: insidesales-com-domain-security
source_filename: insidesales-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.insidesales.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 15:35:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: helpcenter.insidesales.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:19:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: callrecordings.insidesales.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: insidesales.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insidesales-com/security/insidesales-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Sales
- Sales Engagement
- Sales Automation
- CRM
- Call Recording
- Artificial Intelligence
- Salesforce
- Microsoft Dynamics
- Enterprise Software
---
