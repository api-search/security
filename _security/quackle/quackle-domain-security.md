---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: quackle.io
  spf: false
hosts:
- cert_expires: Jan 22 00:57:37 2027 GMT
  host: quackle.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quackle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quackle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Quackle
provider_slug: quackle
slug: quackle-domain-security
source_filename: quackle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quackle.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 00:57:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quackle.io\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quackle/security/quackle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Collaboration
- Scheduling
- Messaging
- Integration
---
