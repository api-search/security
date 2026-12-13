---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: stimhaus.ai
  spf: true
hosts:
- cert_expires: Jan 23 05:28:04 2027 GMT
  host: stimhaus.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stimhaus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stimhaus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Stimhaus
provider_slug: stimhaus-ai
slug: stimhaus-ai-domain-security
source_filename: stimhaus-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stimhaus.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 05:28:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stimhaus.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stimhaus-ai/security/stimhaus-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Conversational Assistant
- WhatsApp
- E-Commerce
- Customer Service
- Company
---
