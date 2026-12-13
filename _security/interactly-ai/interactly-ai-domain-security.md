---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: interactly.ai
  spf: true
hosts:
- cert_expires: Jan 11 20:40:10 2027 GMT
  host: www.interactly.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Interactly AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Interactly AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Interactly AI
provider_slug: interactly-ai
slug: interactly-ai-domain-security
source_filename: interactly-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.interactly.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 20:40:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: interactly.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/interactly-ai/security/interactly-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Artificial Intelligence
- Voice
- Automation
- HIPAA
---
