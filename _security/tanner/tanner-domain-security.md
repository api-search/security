---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: tanner.cl
  spf: true
hosts:
- cert_expires: May  9 14:11:35 2027 GMT
  host: tanner.cl
  hsts: true
  hsts_max_age: 15724800
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tanner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tanner, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tanner
provider_slug: tanner
slug: tanner-domain-security
source_filename: tanner-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tanner.cl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 14:11:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: tanner.cl\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tanner/security/tanner-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Banking
- Insurance
- Investment
- Automotive
---
