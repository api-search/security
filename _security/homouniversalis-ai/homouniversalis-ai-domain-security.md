---
api_specs:
- filename: homouniversalis-ai-a2a-api-openapi.yml
  format: yaml
  label: Homo Universalis A2a API
  slug: homouniversalis-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-a2a-api-openapi.yml
- filename: homouniversalis-ai-agora-api-openapi.yml
  format: yaml
  label: Homo Universalis Agora API
  slug: homouniversalis-ai-agora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-agora-api-openapi.yml
- filename: homouniversalis-ai-mcp-api-openapi.yml
  format: yaml
  label: Homo Universalis MCP API
  slug: homouniversalis-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-mcp-api-openapi.yml
- filename: homouniversalis-ai-sfumato-api-openapi.yml
  format: yaml
  label: Homo Universalis Sfumato API
  slug: homouniversalis-ai-sfumato-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-sfumato-api-openapi.yml
- filename: homouniversalis-ai-well-known-api-openapi.yml
  format: yaml
  label: Homo Universalis .well Known API
  slug: homouniversalis-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-well-known-api-openapi.yml
- filename: homouniversalis-ai-wing-iii-x402-sovereign-bazaar-api-openapi.yml
  format: yaml
  label: Homo Universalis Wing III x402 Sovereign Bazaar API
  slug: homouniversalis-ai-wing-iii-x402-sovereign-bazaar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-wing-iii-x402-sovereign-bazaar-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: homouniversalis.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 19 11:41:37 2027 GMT
  host: homouniversalis.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Homo Universalis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Homo Universalis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Homo Universalis
provider_slug: homouniversalis-ai
slug: homouniversalis-ai-domain-security
source_filename: homouniversalis-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: homouniversalis.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 11:41:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: homouniversalis.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/homouniversalis-ai/security/homouniversalis-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- MCP
- A2A
- Agents
- Verification
- Post-Quantum Cryptography
- EU Cyber Resilience Act
- x402
- Astronomy
- Security
---
