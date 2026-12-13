---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: trypinchy.com
  spf: true
hosts:
- cert_expires: Feb  6 09:20:20 2027 GMT
  host: trypinchy.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pinchy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinchy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pinchy
provider_slug: trypinchy-com
slug: trypinchy-com-domain-security
source_filename: trypinchy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trypinchy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:20:20 2027 GMT\n  hsts: false\ndomains:\n- domain: trypinchy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trypinchy-com/security/trypinchy-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Discount Codes
- Coupons
- AI Agents
---
