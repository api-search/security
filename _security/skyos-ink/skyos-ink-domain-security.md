---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: skyos.ink
  spf: true
hosts:
- cert_expires: Dec 30 16:41:29 2026 GMT
  host: skyos.ink
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SkyOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SkyOS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SkyOS
provider_slug: skyos-ink
slug: skyos-ink-domain-security
source_filename: skyos-ink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skyos.ink\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 16:41:29 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: skyos.ink\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skyos-ink/security/skyos-ink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Memory
- Productivity
- Chatbots
- Privacy
---
