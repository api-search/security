---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: '0'
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: humoniq.ai
  spf: true
hosts:
- cert_expires: Feb 17 15:46:53 2027 GMT
  host: humoniq.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Humoniq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humoniq, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=0).'
provider_name: Humoniq
provider_slug: humoniq
slug: humoniq-domain-security
source_filename: humoniq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: humoniq.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 15:46:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: humoniq.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: '0'\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humoniq/security/humoniq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Airlines
- Travel
- Customer Support
- Artificial Intelligence
- Conversational AI
- Voice AI
- Y Combinator
---
