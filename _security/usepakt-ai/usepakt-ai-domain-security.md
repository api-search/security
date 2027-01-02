---
api_specs:
- filename: usepakt-ai-api-keys-api-openapi.yml
  format: yaml
  label: Pakt Api Keys API
  slug: usepakt-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-api-keys-api-openapi.yml
- filename: usepakt-ai-execution-completions-api-openapi.yml
  format: yaml
  label: Pakt Execution Completions API
  slug: usepakt-ai-execution-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-execution-completions-api-openapi.yml
- filename: usepakt-ai-execution-context-api-openapi.yml
  format: yaml
  label: Pakt Execution Context API
  slug: usepakt-ai-execution-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-execution-context-api-openapi.yml
- filename: usepakt-ai-execution-proposals-api-openapi.yml
  format: yaml
  label: Pakt Execution Proposals API
  slug: usepakt-ai-execution-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-execution-proposals-api-openapi.yml
- filename: usepakt-ai-gateway-api-openapi.yml
  format: yaml
  label: Pakt Gateway API
  slug: usepakt-ai-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-gateway-api-openapi.yml
- filename: usepakt-ai-hyperliquid-api-openapi.yml
  format: yaml
  label: Pakt Hyperliquid API
  slug: usepakt-ai-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-hyperliquid-api-openapi.yml
- filename: usepakt-ai-pakt-drafts-api-openapi.yml
  format: yaml
  label: Pakt Pakt Drafts API
  slug: usepakt-ai-pakt-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-pakt-drafts-api-openapi.yml
- filename: usepakt-ai-pakt-templates-api-openapi.yml
  format: yaml
  label: Pakt Pakt Templates API
  slug: usepakt-ai-pakt-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-pakt-templates-api-openapi.yml
- filename: usepakt-ai-pakts-api-openapi.yml
  format: yaml
  label: Pakt Pakts API
  slug: usepakt-ai-pakts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-pakts-api-openapi.yml
- filename: usepakt-ai-polymarket-api-openapi.yml
  format: yaml
  label: Pakt Polymarket API
  slug: usepakt-ai-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-polymarket-api-openapi.yml
- filename: usepakt-ai-portfolio-api-openapi.yml
  format: yaml
  label: Pakt Portfolio API
  slug: usepakt-ai-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-portfolio-api-openapi.yml
- filename: usepakt-ai-service-budget-allowance-api-openapi.yml
  format: yaml
  label: Pakt Service Budget Allowance API
  slug: usepakt-ai-service-budget-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-service-budget-allowance-api-openapi.yml
- filename: usepakt-ai-service-budget-claims-api-openapi.yml
  format: yaml
  label: Pakt Service Budget Claims API
  slug: usepakt-ai-service-budget-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-service-budget-claims-api-openapi.yml
- filename: usepakt-ai-service-budget-settlements-api-openapi.yml
  format: yaml
  label: Pakt Service Budget Settlements API
  slug: usepakt-ai-service-budget-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-service-budget-settlements-api-openapi.yml
- filename: usepakt-ai-yield-api-openapi.yml
  format: yaml
  label: Pakt Yield API
  slug: usepakt-ai-yield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-yield-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usepakt.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 13:04:29 2027 GMT
  host: usepakt.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pakt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pakt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pakt
provider_slug: usepakt-ai
slug: usepakt-ai-domain-security
source_filename: usepakt-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usepakt.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:04:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usepakt.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usepakt-ai/security/usepakt-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agentic Finance
- Transaction Signing
- Spending Limits
- Cryptocurrency
- Trading
- Payments
- MCP
---
