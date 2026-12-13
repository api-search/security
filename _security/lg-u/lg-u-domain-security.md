---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: lguplus.com
  spf: false
hosts:
- cert_expires: Jan  7 23:54:05 2027 GMT
  host: www.lguplus.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LG Uplus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LG Uplus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LG Uplus
provider_slug: lg-u
slug: lg-u-domain-security
source_filename: lg-u-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lguplus.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 23:54:05 2027 GMT\n  hsts: null\ndomains:\n- domain: lguplus.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lg-u/security/lg-u-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Telecommunications
- South Korea
- Mobile
- Broadband
---
