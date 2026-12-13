---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vendo-ai.com
  spf: true
hosts:
- cert_expires: Dec 29 14:05:50 2026 GMT
  host: vendo-ai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vendo AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vendo AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vendo AI
provider_slug: vendo-ai-com
slug: vendo-ai-com-domain-security
source_filename: vendo-ai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vendo-ai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 14:05:50 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vendo-ai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vendo-ai-com/security/vendo-ai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Sales Automation
- Sales Development
- Lead Generation
- AI Voice Agent
- AI Text Agent
- B2B SaaS
- Marketing Agencies
---
