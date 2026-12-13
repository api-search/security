---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: windsor.ai
  spf: true
hosts:
- cert_expires: Jan 25 15:58:37 2027 GMT
  host: windsor.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Windsor.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Windsor.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Windsor.ai
provider_slug: windsor-ai
slug: windsor-ai-domain-security
source_filename: windsor-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: windsor.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:58:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: windsor.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/windsor-ai/security/windsor-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Integration
- ETL
- Analytics
- AI Insights
- Marketing Data
- No-Code
---
