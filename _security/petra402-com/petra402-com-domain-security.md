---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: petra402.com
  spf: true
hosts:
- cert_expires: Feb 10 19:21:36 2027 GMT
  host: petra402.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: petra402 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for petra402, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: petra402
provider_slug: petra402-com
slug: petra402-com-domain-security
source_filename: petra402-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: petra402.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:21:36 2027 GMT\n  hsts: null\ndomains:\n- domain: petra402.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/petra402-com/security/petra402-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Markdown
- Web Scraping
- USDC
- Payments
---
