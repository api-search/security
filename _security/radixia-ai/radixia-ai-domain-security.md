---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - mcp
      - h2
      - h3
      target: mcp.radixia.ai
    published: true
  dnssec: true
  domain: radixia.ai
  spf: true
hosts:
- cert_expires: Feb  4 05:57:24 2027 GMT
  host: radixia.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Radixia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Radixia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Radixia
provider_slug: radixia-ai
slug: radixia-ai-domain-security
source_filename: radixia-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: radixia.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:57:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: radixia.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: mcp.radixia.ai\n      alpn:\n      - mcp\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/radixia-ai/security/radixia-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Open Infrastructure
- Agent Architecture
- Sovereign Cloud
- Enterprise
---
