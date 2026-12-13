---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: genspark.ai
  spf: true
hosts:
- cert_expires: Feb 22 07:21:55 2027 GMT
  host: www.genspark.ai
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Genspark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genspark, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Genspark
provider_slug: genspark
slug: genspark-domain-security
source_filename: genspark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.genspark.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 07:21:55 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: genspark.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genspark/security/genspark-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Productivity
- Automation
- Search
- Workspace
- A2A
- AI Workspace
- Design Tools
- Business Productivity
- AI Models
---
