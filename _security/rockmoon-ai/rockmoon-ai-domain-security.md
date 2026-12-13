---
api_specs:
- filename: rockmoon-ai-core-openapi-generated.yml
  format: yaml
  label: Rockmoon core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockmoon-ai/openapi/_ae-authored/rockmoon-ai-core-openapi-generated.yml
- filename: rockmoon-ai-financials-openapi-generated.yml
  format: yaml
  label: Rockmoon financials API
  slug: financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockmoon-ai/openapi/_ae-authored/rockmoon-ai-financials-openapi-generated.yml
- filename: rockmoon-ai-segments-openapi-generated.yml
  format: yaml
  label: Rockmoon segments API
  slug: segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockmoon-ai/openapi/_ae-authored/rockmoon-ai-segments-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rockmoon.ai
  spf: true
hosts:
- cert_expires: Jan 13 13:20:05 2027 GMT
  host: rockmoon.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rockmoon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rockmoon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rockmoon
provider_slug: rockmoon-ai
slug: rockmoon-ai-domain-security
source_filename: rockmoon-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rockmoon.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 13:20:05 2027 GMT\n  hsts: false\ndomains:\n- domain: rockmoon.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rockmoon-ai/security/rockmoon-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Financial Data
- Artificial Intelligence
- MCP
- XBRL
- Audited
---
