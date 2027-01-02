---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: inversionsemi.com
  spf: true
hosts:
- cert_expires: Feb 24 17:09:02 2027 GMT
  host: www.inversionsemi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Inversion Semiconductor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inversion Semiconductor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Inversion Semiconductor
provider_slug: inversion-semiconductor
slug: inversion-semiconductor-domain-security
source_filename: inversion-semiconductor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inversionsemi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:09:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: inversionsemi.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inversion-semiconductor/security/inversion-semiconductor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Semiconductors
- Startups
- Y Combinator
- Technology
---
