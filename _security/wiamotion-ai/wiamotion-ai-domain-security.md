---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wiamotion.ai
  spf: true
hosts:
- cert_expires: Feb 26 02:20:18 2027 GMT
  host: wiamotion.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WIA Motion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WIA Motion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WIA Motion
provider_slug: wiamotion-ai
slug: wiamotion-ai-domain-security
source_filename: wiamotion-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wiamotion.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:20:18 2027 GMT\n  hsts: false\ndomains:\n- domain: wiamotion.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wiamotion-ai/security/wiamotion-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Video
- E-Commerce
- Marketing
- Automation
- Platform
---
