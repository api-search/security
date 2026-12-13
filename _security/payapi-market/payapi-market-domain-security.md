---
api_specs:
- filename: payapi-market-agent-api-openapi.yml
  format: yaml
  label: PayAPI Market Agent API
  slug: payapi-market-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payapi-market/openapi/payapi-market-agent-api-openapi.yml
- filename: payapi-market-discovery-api-openapi.yml
  format: yaml
  label: PayAPI Market Discovery API
  slug: payapi-market-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payapi-market/openapi/payapi-market-discovery-api-openapi.yml
- filename: payapi-market-openapi-json-api-openapi.yml
  format: yaml
  label: PayAPI Market Openapi.json API
  slug: payapi-market-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payapi-market/openapi/payapi-market-openapi-json-api-openapi.yml
- filename: payapi-market-payapi-house-agents-api-openapi.yml
  format: yaml
  label: PayAPI Market PayAPI house agents API
  slug: payapi-market-payapi-house-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payapi-market/openapi/payapi-market-payapi-house-agents-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: payapi.market
  spf: true
hosts:
- cert_expires: Jan 10 06:55:59 2027 GMT
  host: payapi.market
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PayAPI Market Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayAPI Market, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PayAPI Market
provider_slug: payapi-market
slug: payapi-market-domain-security
source_filename: payapi-market-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payapi.market\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 06:55:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: payapi.market\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/payapi-market/security/payapi-market-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Artificial Intelligence
- Payments
- Blockchain
- USDC
---
