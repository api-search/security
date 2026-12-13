---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sematryx.com
  spf: true
hosts:
- cert_expires: Jan 13 16:28:52 2027 GMT
  host: sematryx.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sematryx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sematryx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Sematryx
provider_slug: sematryx-com
slug: sematryx-com-domain-security
source_filename: sematryx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sematryx.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 16:28:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sematryx.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sematryx-com/security/sematryx-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Optimization
- Compliance
- Analytics
---
