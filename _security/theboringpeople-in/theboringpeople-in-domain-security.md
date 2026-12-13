---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: theboringpeople.in
  spf: true
hosts:
- cert_expires: Feb 14 15:24:24 2027 GMT
  host: theboringpeople.in
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Boring Studios Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boring Studios, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Boring Studios
provider_slug: theboringpeople-in
slug: theboringpeople-in-domain-security
source_filename: theboringpeople-in-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theboringpeople.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:24:24 2027 GMT\n  hsts: null\ndomains:\n- domain: theboringpeople.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theboringpeople-in/security/theboringpeople-in-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Film
- Advertising
- Artificial Intelligence
- Production
- Storytelling
---
