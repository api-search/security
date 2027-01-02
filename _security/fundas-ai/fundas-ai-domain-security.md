---
api_specs:
- filename: fundas-ai-account-api-openapi.yml
  format: yaml
  label: Fundas Account API
  slug: fundas-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-account-api-openapi.yml
- filename: fundas-ai-alerts-api-openapi.yml
  format: yaml
  label: Fundas Alerts API
  slug: fundas-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-alerts-api-openapi.yml
- filename: fundas-ai-answers-api-openapi.yml
  format: yaml
  label: Fundas Answers API
  slug: fundas-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-answers-api-openapi.yml
- filename: fundas-ai-any-metric-api-openapi.yml
  format: yaml
  label: Fundas Any metric API
  slug: fundas-ai-any-metric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-any-metric-api-openapi.yml
- filename: fundas-ai-delta-loads-api-openapi.yml
  format: yaml
  label: Fundas Delta loads API
  slug: fundas-ai-delta-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-delta-loads-api-openapi.yml
- filename: fundas-ai-freight-supply-chains-api-openapi.yml
  format: yaml
  label: Fundas Freight & supply chains API
  slug: fundas-ai-freight-supply-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-freight-supply-chains-api-openapi.yml
- filename: fundas-ai-housing-construction-api-openapi.yml
  format: yaml
  label: Fundas Housing & construction API
  slug: fundas-ai-housing-construction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-housing-construction-api-openapi.yml
- filename: fundas-ai-mcp-api-openapi.yml
  format: yaml
  label: Fundas MCP API
  slug: fundas-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-mcp-api-openapi.yml
- filename: fundas-ai-metadata-api-openapi.yml
  format: yaml
  label: Fundas Metadata API
  slug: fundas-ai-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-metadata-api-openapi.yml
- filename: fundas-ai-public-companies-api-openapi.yml
  format: yaml
  label: Fundas Public companies API
  slug: fundas-ai-public-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-public-companies-api-openapi.yml
- filename: fundas-ai-query-api-openapi.yml
  format: yaml
  label: Fundas Query API
  slug: fundas-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-query-api-openapi.yml
- filename: fundas-ai-restaurants-food-api-openapi.yml
  format: yaml
  label: Fundas Restaurants & food API
  slug: fundas-ai-restaurants-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-restaurants-food-api-openapi.yml
- filename: fundas-ai-retail-e-commerce-api-openapi.yml
  format: yaml
  label: Fundas Retail & e-commerce API
  slug: fundas-ai-retail-e-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-retail-e-commerce-api-openapi.yml
- filename: fundas-ai-small-business-loans-api-openapi.yml
  format: yaml
  label: Fundas Small business loans API
  slug: fundas-ai-small-business-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-small-business-loans-api-openapi.yml
- filename: fundas-ai-travel-tourism-api-openapi.yml
  format: yaml
  label: Fundas Travel & tourism API
  slug: fundas-ai-travel-tourism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-travel-tourism-api-openapi.yml
- filename: fundas-ai-world-economy-api-openapi.yml
  format: yaml
  label: Fundas World economy API
  slug: fundas-ai-world-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-world-economy-api-openapi.yml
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
  domain: fundas.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 30 23:52:56 2027 GMT
  host: fundas.ai
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fundas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fundas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fundas
provider_slug: fundas-ai
slug: fundas-ai-domain-security
source_filename: fundas-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fundas.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:52:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: fundas.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fundas-ai/security/fundas-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Customer Intelligence
- E-Commerce
- Economic Data
- Public Data
- MCP
- Shopify
- BigCommerce
- Site Selection
- AI Agents
---
