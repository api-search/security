---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: lexroom.ai
  spf: true
hosts:
- cert_expires: Jan 25 00:46:04 2027 GMT
  host: www.lexroom.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lexroom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lexroom, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lexroom
provider_slug: lexroom
slug: lexroom-domain-security
source_filename: lexroom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lexroom.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:46:04 2027 GMT\n  hsts: false\ndomains:\n- domain: lexroom.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lexroom/security/lexroom-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Legal Tech
- Artificial Intelligence
- Software-as-a-Service
- Europe
- Document Automation
---
