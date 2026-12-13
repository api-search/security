---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: ppt.ai
  spf: true
hosts:
- cert_expires: Jan  5 07:33:15 2027 GMT
  host: ppt.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PPT AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PPT AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PPT AI
provider_slug: ppt-ai
slug: ppt-ai-domain-security
source_filename: ppt-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ppt.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 07:33:15 2027 GMT\n  hsts: false\ndomains:\n- domain: ppt.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ppt-ai/security/ppt-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Presentation
- Productivity
- Software-as-a-Service
- Automation
---
