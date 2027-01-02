---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: ridgeline.ai
  spf: true
hosts:
- cert_expires: Mar  7 02:16:43 2027 GMT
  host: ridgeline.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ridgeline Ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ridgeline Ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ridgeline Ai
provider_slug: ridgeline-ai
slug: ridgeline-ai-domain-security
source_filename: ridgeline-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ridgeline.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:16:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ridgeline.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ridgeline-ai/security/ridgeline-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Investment
- Artificial Intelligence
- Portfolio
- Fintech
---
