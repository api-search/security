---
api_specs:
- filename: evidencemd-ai-openapi.json
  format: json
  label: EvidenceMD API
  slug: evidencemd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidencemd-ai/openapi/evidencemd-ai-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: evidencemd.ai
  spf: true
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: evidencemd.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EvidenceMD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EvidenceMD, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: EvidenceMD
provider_slug: evidencemd-ai
slug: evidencemd-ai-domain-security
source_filename: evidencemd-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evidencemd.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: evidencemd.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evidencemd-ai/security/evidencemd-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Clinical Reasoning
- Clinical Decision Support
- Medical AI
- Citations
- OpenAI-Compatible
- MCP
---
