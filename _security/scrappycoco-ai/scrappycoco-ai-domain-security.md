---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scrappycoco.ai
  spf: false
hosts:
- cert_expires: Jan 19 04:26:45 2027 GMT
  host: scrappycoco.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Coco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coco, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Coco
provider_slug: scrappycoco-ai
slug: scrappycoco-ai-domain-security
source_filename: scrappycoco-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrappycoco.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:26:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scrappycoco.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrappycoco-ai/security/scrappycoco-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AI Agents
- B2B Data
- Growth Tools
---
