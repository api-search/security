---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: code24.nl
  spf: true
hosts:
- cert_expires: Feb  8 01:04:52 2027 GMT
  host: www.code24.nl
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Code24 BV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Code24 BV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Code24 BV
provider_slug: code24-bv
slug: code24-bv-domain-security
source_filename: code24-bv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.code24.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:04:52 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: code24.nl\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/code24-bv/security/code24-bv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- EPD
- Clinical Data Repository
- openEHR
- Value Added Reseller
---
