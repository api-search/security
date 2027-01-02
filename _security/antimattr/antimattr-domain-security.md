---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: antimattr.one
  spf: true
hosts:
- cert_expires: Mar  9 02:59:59 2027 GMT
  host: www.antimattr.one
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: antimattr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for antimattr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: antimattr
provider_slug: antimattr
slug: antimattr-domain-security
source_filename: antimattr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.antimattr.one\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 02:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: antimattr.one\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/antimattr/security/antimattr-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Hardware
- Voice Interfaces
- AI Agents
- Wearables
- Productivity
- Y Combinator
---
