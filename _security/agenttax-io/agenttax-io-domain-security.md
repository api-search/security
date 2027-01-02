---
api_specs:
- filename: agenttax-io-api-keys-api-openapi.yml
  format: yaml
  label: AgentTax API Keys API
  slug: agenttax-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-api-keys-api-openapi.yml
- filename: agenttax-io-auth-api-openapi.yml
  format: yaml
  label: AgentTax Auth API
  slug: agenttax-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-auth-api-openapi.yml
- filename: agenttax-io-capital-gains-api-openapi.yml
  format: yaml
  label: AgentTax Capital Gains API
  slug: agenttax-io-capital-gains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-capital-gains-api-openapi.yml
- filename: agenttax-io-discovery-api-openapi.yml
  format: yaml
  label: AgentTax Discovery API
  slug: agenttax-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-discovery-api-openapi.yml
- filename: agenttax-io-export-api-openapi.yml
  format: yaml
  label: AgentTax Export API
  slug: agenttax-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-export-api-openapi.yml
- filename: agenttax-io-network-api-openapi.yml
  format: yaml
  label: AgentTax Network API
  slug: agenttax-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-network-api-openapi.yml
- filename: agenttax-io-nexus-api-openapi.yml
  format: yaml
  label: AgentTax Nexus API
  slug: agenttax-io-nexus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-nexus-api-openapi.yml
- filename: agenttax-io-onboarding-api-openapi.yml
  format: yaml
  label: AgentTax Onboarding API
  slug: agenttax-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-onboarding-api-openapi.yml
- filename: agenttax-io-partners-api-openapi.yml
  format: yaml
  label: AgentTax Partners API
  slug: agenttax-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-partners-api-openapi.yml
- filename: agenttax-io-pricing-api-openapi.yml
  format: yaml
  label: AgentTax Pricing API
  slug: agenttax-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-pricing-api-openapi.yml
- filename: agenttax-io-rates-api-openapi.yml
  format: yaml
  label: AgentTax Rates API
  slug: agenttax-io-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-rates-api-openapi.yml
- filename: agenttax-io-tax-calculation-api-openapi.yml
  format: yaml
  label: AgentTax Tax Calculation API
  slug: agenttax-io-tax-calculation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-tax-calculation-api-openapi.yml
- filename: agenttax-io-transactions-api-openapi.yml
  format: yaml
  label: AgentTax Transactions API
  slug: agenttax-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-transactions-api-openapi.yml
- filename: agenttax-io-usage-api-openapi.yml
  format: yaml
  label: AgentTax Usage API
  slug: agenttax-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-usage-api-openapi.yml
- filename: agenttax-io-verification-api-openapi.yml
  format: yaml
  label: AgentTax Verification API
  slug: agenttax-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-verification-api-openapi.yml
- filename: agenttax-io-wallets-api-openapi.yml
  format: yaml
  label: AgentTax Wallets API
  slug: agenttax-io-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agenttax.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 18:48:20 2027 GMT
  host: agenttax.io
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
name: AgentTax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentTax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AgentTax
provider_slug: agenttax-io
slug: agenttax-io-domain-security
source_filename: agenttax-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agenttax.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:48:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agenttax.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agenttax-io/security/agenttax-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tax
- Sales Tax
- Capital Gains
- AI Agents
- Agentic Commerce
- x402
- MCP
- Payments
- Compliance
---
