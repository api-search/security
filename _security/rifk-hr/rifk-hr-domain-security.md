---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rifk.hr
  spf: false
hosts:
- cert_expires: Jan 28 05:42:44 2027 GMT
  host: rifk.hr
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RIFK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RIFK, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: RIFK
provider_slug: rifk-hr
slug: rifk-hr-domain-security
source_filename: rifk-hr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rifk.hr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:42:44 2027 GMT\n  hsts: false\ndomains:\n- domain: rifk.hr\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rifk-hr/security/rifk-hr-domain-security.yml
summary_line: TLSv1.3
tags:
- Accounting
- Financial Services
- Croatia
- Small Business
- Bookkeeping
---
