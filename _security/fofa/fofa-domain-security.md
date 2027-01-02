---
description: ''
domains:
- bimi: false
  caa:
  - fofa.info.cdn.cloudflare.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: fofa.info
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 19:35:23 2027 GMT
  host: fofa.info
  hsts: null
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FOFA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FOFA, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: FOFA
provider_slug: fofa
slug: fofa-domain-security
source_filename: fofa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fofa.info\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 19:35:23 2027 GMT\n  hsts: null\ndomains:\n- domain: fofa.info\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - fofa.info.cdn.cloudflare.net.\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fofa/security/fofa-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Cybersecurity
- Search Engines
- Threat Intelligence
- Asset Discovery
---
