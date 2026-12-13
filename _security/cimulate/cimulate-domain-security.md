---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: cimulate.ai
  spf: true
hosts:
- cert_expires: Feb  4 05:04:53 2027 GMT
  host: cimulate.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cimulate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cimulate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cimulate
provider_slug: cimulate
slug: cimulate-domain-security
source_filename: cimulate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cimulate.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:04:53 2027 GMT\n  hsts: false\ndomains:\n- domain: cimulate.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cimulate/security/cimulate-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- E-Commerce
- Search
- Product Discovery
- Recommendations
- Agentic Commerce
- MCP
- Retail
- Conversational AI
---
