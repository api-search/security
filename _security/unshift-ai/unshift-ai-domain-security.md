---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: unshift.ai
  spf: true
hosts:
- cert_expires: Dec 24 23:31:58 2026 GMT
  host: unshift.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Unshift AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unshift AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Unshift AI
provider_slug: unshift-ai
slug: unshift-ai-domain-security
source_filename: unshift-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unshift.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:31:58 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unshift.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unshift-ai/security/unshift-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Website Builder
- Software-as-a-Service
- Low-Code
---
