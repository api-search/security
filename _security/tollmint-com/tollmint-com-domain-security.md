---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tollmint.com
  spf: false
hosts:
- cert_expires: Feb 21 15:28:07 2027 GMT
  host: tollmint.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tollmint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tollmint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Tollmint
provider_slug: tollmint-com
slug: tollmint-com-domain-security
source_filename: tollmint-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tollmint.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:28:07 2027 GMT\n  hsts: false\ndomains:\n- domain: tollmint.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tollmint-com/security/tollmint-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Data
- Autonomous Agents
- Pay-per-call
- Machine Learning
---
