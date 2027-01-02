---
api_specs:
- filename: pubfi-ai-account-routes-api-openapi.yml
  format: yaml
  label: PubFi Account Routes API
  slug: pubfi-ai-account-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-account-routes-api-openapi.yml
- filename: pubfi-ai-capabilities-api-openapi.yml
  format: yaml
  label: PubFi Capabilities API
  slug: pubfi-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-capabilities-api-openapi.yml
- filename: pubfi-ai-credit-auto-reload-routes-api-openapi.yml
  format: yaml
  label: PubFi Credit Auto Reload Routes API
  slug: pubfi-ai-credit-auto-reload-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-credit-auto-reload-routes-api-openapi.yml
- filename: pubfi-ai-docs-api-openapi.yml
  format: yaml
  label: PubFi Docs API
  slug: pubfi-ai-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-docs-api-openapi.yml
- filename: pubfi-ai-health-api-openapi.yml
  format: yaml
  label: PubFi Health API
  slug: pubfi-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-health-api-openapi.yml
- filename: pubfi-ai-mcp-api-openapi.yml
  format: yaml
  label: PubFi MCP API
  slug: pubfi-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-mcp-api-openapi.yml
- filename: pubfi-ai-operation-pricing-inventory-api-openapi.yml
  format: yaml
  label: PubFi Operation Pricing Inventory API
  slug: pubfi-ai-operation-pricing-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-operation-pricing-inventory-api-openapi.yml
- filename: pubfi-ai-registry-v2-api-openapi.yml
  format: yaml
  label: PubFi Registry v2 API
  slug: pubfi-ai-registry-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-registry-v2-api-openapi.yml
- filename: pubfi-ai-status-routes-api-openapi.yml
  format: yaml
  label: PubFi Status::routes API
  slug: pubfi-ai-status-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-status-routes-api-openapi.yml
- filename: pubfi-ai-usage-corrections-api-openapi.yml
  format: yaml
  label: PubFi Usage Corrections API
  slug: pubfi-ai-usage-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-usage-corrections-api-openapi.yml
- filename: pubfi-ai-x402-offer-receipt-api-openapi.yml
  format: yaml
  label: PubFi X402 Offer Receipt API
  slug: pubfi-ai-x402-offer-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-x402-offer-receipt-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pubfi.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 19:33:10 2027 GMT
  host: pubfi.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 12:35:18 2027 GMT
  host: api.pubfi.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PubFi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PubFi, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PubFi
provider_slug: pubfi-ai
slug: pubfi-ai-domain-security
source_filename: pubfi-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pubfi.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:33:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pubfi.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:35:18 2027 GMT\n  hsts: null\ndomains:\n- domain: pubfi.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pubfi-ai/security/pubfi-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Data
- Artificial Intelligence
- Agent-Native
---
