---
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: pcblt.com
  spf: false
hosts:
- cert_expires: Jan  9 20:33:50 2027 GMT
  host: pcblt.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PCBLT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PCBLT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PCBLT
provider_slug: pcblt-com
slug: pcblt-com-domain-security
source_filename: pcblt-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pcblt.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 20:33:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pcblt.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/pcblt-com/security/pcblt-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Tools
- Live-Checks
- Free
---
