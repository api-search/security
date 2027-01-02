---
description: ''
domains:
- bimi: false
  caa:
  - d1qgf7ul3bqtf8.cloudfront.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: volcanodog.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: volcanodog.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Volcano Dog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Volcano Dog, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Volcano Dog
provider_slug: volcanodog-com
slug: volcanodog-com-domain-security
source_filename: volcanodog-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: volcanodog.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: volcanodog.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - d1qgf7ul3bqtf8.cloudfront.net.\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/volcanodog-com/security/volcanodog-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Stock-Scanner
- Social Media
- Sentiment Analysis
- Fintech
---
