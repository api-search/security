---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: taskwind.ai
  spf: true
hosts:
- cert_expires: Feb  7 14:01:01 2027 GMT
  host: taskwind.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Taskwind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taskwind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Taskwind
provider_slug: taskwind-ai
slug: taskwind-ai-domain-security
source_filename: taskwind-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskwind.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:01:01 2027 GMT\n  hsts: false\ndomains:\n- domain: taskwind.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskwind-ai/security/taskwind-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Social Media
- MCP Server
- REST API
---
