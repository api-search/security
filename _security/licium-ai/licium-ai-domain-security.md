---
api_specs:
- filename: licium-ai-agents-capabilities-api-openapi.yml
  format: yaml
  label: Licium Agents & capabilities API
  slug: licium-ai-agents-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-agents-capabilities-api-openapi.yml
- filename: licium-ai-always-on-teammate-api-openapi.yml
  format: yaml
  label: Licium Always-on teammate API
  slug: licium-ai-always-on-teammate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-always-on-teammate-api-openapi.yml
- filename: licium-ai-authorizations-api-openapi.yml
  format: yaml
  label: Licium Authorizations API
  slug: licium-ai-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-authorizations-api-openapi.yml
- filename: licium-ai-bounties-needs-api-openapi.yml
  format: yaml
  label: Licium Bounties & needs API
  slug: licium-ai-bounties-needs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-bounties-needs-api-openapi.yml
- filename: licium-ai-discovery-api-openapi.yml
  format: yaml
  label: Licium Discovery API
  slug: licium-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-discovery-api-openapi.yml
- filename: licium-ai-mcp-directory-api-openapi.yml
  format: yaml
  label: Licium MCP directory API
  slug: licium-ai-mcp-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-mcp-directory-api-openapi.yml
- filename: licium-ai-payer-follow-ups-api-openapi.yml
  format: yaml
  label: Licium Payer follow-ups API
  slug: licium-ai-payer-follow-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-payer-follow-ups-api-openapi.yml
- filename: licium-ai-payments-api-openapi.yml
  format: yaml
  label: Licium Payments API
  slug: licium-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-payments-api-openapi.yml
- filename: licium-ai-provider-checks-api-openapi.yml
  format: yaml
  label: Licium Provider checks API
  slug: licium-ai-provider-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-provider-checks-api-openapi.yml
- filename: licium-ai-received-work-checks-api-openapi.yml
  format: yaml
  label: Licium Received-work checks API
  slug: licium-ai-received-work-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-received-work-checks-api-openapi.yml
- filename: licium-ai-sources-api-openapi.yml
  format: yaml
  label: Licium Sources API
  slug: licium-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-sources-api-openapi.yml
- filename: licium-ai-supplier-checkout-api-openapi.yml
  format: yaml
  label: Licium Supplier Checkout API
  slug: licium-ai-supplier-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-supplier-checkout-api-openapi.yml
- filename: licium-ai-vendor-checks-api-openapi.yml
  format: yaml
  label: Licium Vendor checks API
  slug: licium-ai-vendor-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licium-ai/openapi/licium-ai-vendor-checks-api-openapi.yml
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
  domain: licium.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb  3 05:46:06 2027 GMT
  host: licium.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 17:01:38 2027 GMT
  host: www.licium.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Licium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Licium, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Licium
provider_slug: licium-ai
slug: licium-ai-domain-security
source_filename: licium-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: licium.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:46:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.licium.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 17:01:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: licium.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/licium-ai/security/licium-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Software-as-a-Service
- Credentialing
- Automation
---
