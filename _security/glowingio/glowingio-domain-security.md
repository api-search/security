---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: glowing.io
  spf: true
hosts:
- cert_expires: Jan 25 15:10:34 2027 GMT
  host: glowing.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Glowing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glowing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Glowing
provider_slug: glowingio
slug: glowingio-domain-security
source_filename: glowingio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glowing.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:10:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: glowing.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glowingio/security/glowingio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hospitality
- Guest Messaging
- Artificial Intelligence
- Translation
- Omnichannel
- Customer Engagement
- Hotels
---
