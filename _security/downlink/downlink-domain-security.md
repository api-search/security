---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: downlink.dev
  spf: false
hosts:
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: downlink.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: app.downlink.dev
  https: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Downlink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Downlink, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Downlink
provider_slug: downlink
slug: downlink-domain-security
source_filename: downlink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: downlink.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: false\n- host: app.downlink.dev\n  https: false\ndomains:\n- domain: downlink.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/downlink/security/downlink-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- LLM
- Large Language Models
- Inference
- Fine-Tuning
- Latency
- OpenAI Compatible
- Y Combinator
---
