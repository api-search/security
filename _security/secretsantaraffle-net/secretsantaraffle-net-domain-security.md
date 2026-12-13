---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: secretsantaraffle.net
  spf: true
hosts:
- cert_expires: Feb  1 09:30:38 2027 GMT
  host: secretsantaraffle.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Secret Santa Generator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Secret Santa Generator, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Secret Santa Generator
provider_slug: secretsantaraffle-net
slug: secretsantaraffle-net-domain-security
source_filename: secretsantaraffle-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: secretsantaraffle.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 09:30:38 2027 GMT\n  hsts: false\ndomains:\n- domain: secretsantaraffle.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secretsantaraffle-net/security/secretsantaraffle-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Secret Santa
- Email
- WhatsApp
- Multilingual
---
