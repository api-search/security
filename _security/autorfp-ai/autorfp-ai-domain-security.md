---
api_specs:
- filename: autorfp-ai-discovery-api-openapi.yml
  format: yaml
  label: AutoRFP.ai Discovery API
  slug: autorfp-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorfp-ai/openapi/autorfp-ai-discovery-api-openapi.yml
- filename: autorfp-ai-mcp-api-openapi.yml
  format: yaml
  label: AutoRFP.ai MCP API
  slug: autorfp-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorfp-ai/openapi/autorfp-ai-mcp-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: autorfp.ai
  spf: true
hosts:
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: autorfp.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AutoRFP.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoRFP.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AutoRFP.ai
provider_slug: autorfp-ai
slug: autorfp-ai-domain-security
source_filename: autorfp-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autorfp.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: autorfp.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autorfp-ai/security/autorfp-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- RFP
- Automation
- Software-as-a-Service
- Fintech
---
