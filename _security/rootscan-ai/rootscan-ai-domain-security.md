---
api_specs:
- filename: rootscan-ai-scan-api-openapi.yml
  format: yaml
  label: Rootscan Scan API
  slug: rootscan-ai-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootscan-ai/openapi/rootscan-ai-scan-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rootscan.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 02:00:06 2027 GMT
  host: rootscan.ai
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rootscan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rootscan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Rootscan
provider_slug: rootscan-ai
slug: rootscan-ai-domain-security
source_filename: rootscan-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rootscan.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:00:06 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: rootscan.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rootscan-ai/security/rootscan-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Penetration Testing
- Vulnerability Scanning
- Website Security
- MCP
- AI Agents
---
