---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pigeonrelay.ai
  spf: false
hosts:
- cert_expires: Dec 21 13:08:32 2026 GMT
  host: pigeonrelay.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PigeonRelay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PigeonRelay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PigeonRelay
provider_slug: pigeonrelay-ai
slug: pigeonrelay-ai-domain-security
source_filename: pigeonrelay-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pigeonrelay.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 21 13:08:32 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pigeonrelay.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pigeonrelay-ai/security/pigeonrelay-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Messaging
- Encryption
- Cross‑model
- Secure
---
