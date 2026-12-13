---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: bluevoice.io
  spf: true
hosts:
- cert_expires: Jan 25 02:00:36 2027 GMT
  host: bluevoice.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blue Voice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blue Voice, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Blue Voice
provider_slug: blue-voice
slug: blue-voice-domain-security
source_filename: blue-voice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bluevoice.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:00:36 2027 GMT\n  hsts: false\ndomains:\n- domain: bluevoice.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blue-voice/security/blue-voice-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Public Safety
- CJIS
- Compliance
---
