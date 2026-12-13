---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: willform.ai
  spf: true
hosts:
- cert_expires: Feb  5 07:17:54 2027 GMT
  host: willform.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Willform AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Willform AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Willform AI
provider_slug: willform-ai
slug: willform-ai-domain-security
source_filename: willform-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: willform.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:17:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: willform.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/willform-ai/security/willform-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
