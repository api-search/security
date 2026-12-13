---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: al.ink
  spf: true
hosts:
- cert_expires: Dec  2 14:50:06 2026 GMT
  host: al.ink
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: alink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for alink, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: alink
provider_slug: al-ink
slug: al-ink-domain-security
source_filename: al-ink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: al.ink\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec  2 14:50:06 2026 GMT\n  hsts: false\ndomains:\n- domain: al.ink\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/al-ink/security/al-ink-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Automation
- Public-Page
- No Sign Up
- Link-Service
---
