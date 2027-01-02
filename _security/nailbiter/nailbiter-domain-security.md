---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: nailbiter.com
  spf: true
hosts:
- cert_expires: Feb  1 06:44:52 2027 GMT
  host: nailbiter.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NAILBITER Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NAILBITER, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: NAILBITER
provider_slug: nailbiter
slug: nailbiter-domain-security
source_filename: nailbiter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nailbiter.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 06:44:52 2027 GMT\n  hsts: false\ndomains:\n- domain: nailbiter.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nailbiter/security/nailbiter-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Video Analytics
- Consumer Behavior
- Market Research
- Retail
- Technology
---
