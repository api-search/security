---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-27'
    index:
    - alpn:
      - h2
      - h3
      target: verant.ai
    published: true
  dnssec: true
  domain: verant.ai
  spf: true
hosts:
- cert_expires: Feb  2 11:26:00 2027 GMT
  host: verant.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Verant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verant, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Verant
provider_slug: verant-ai
slug: verant-ai-domain-security
source_filename: verant-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verant.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:26:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: verant.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: true\n    index:\n    - target: verant.ai\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/verant-ai/security/verant-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Proofreading
- Websites
- SEO
- Content
---
