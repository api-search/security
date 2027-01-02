---
api_specs:
- filename: vermarco-com-agents-api-openapi.yml
  format: yaml
  label: Vermarco Agents API
  slug: vermarco-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-agents-api-openapi.yml
- filename: vermarco-com-ingress-api-openapi.yml
  format: yaml
  label: Vermarco Ingress API
  slug: vermarco-com-ingress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-ingress-api-openapi.yml
- filename: vermarco-com-marketplace-api-openapi.yml
  format: yaml
  label: Vermarco Marketplace API
  slug: vermarco-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-marketplace-api-openapi.yml
- filename: vermarco-com-mcp-api-openapi.yml
  format: yaml
  label: Vermarco MCP API
  slug: vermarco-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-mcp-api-openapi.yml
- filename: vermarco-com-platform-api-openapi.yml
  format: yaml
  label: Vermarco Platform API
  slug: vermarco-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-platform-api-openapi.yml
- filename: vermarco-com-provenance-api-openapi.yml
  format: yaml
  label: Vermarco Provenance API
  slug: vermarco-com-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-provenance-api-openapi.yml
- filename: vermarco-com-purchasing-api-openapi.yml
  format: yaml
  label: Vermarco Purchasing API
  slug: vermarco-com-purchasing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-purchasing-api-openapi.yml
- filename: vermarco-com-ratings-api-openapi.yml
  format: yaml
  label: Vermarco Ratings API
  slug: vermarco-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-ratings-api-openapi.yml
- filename: vermarco-com-selling-api-openapi.yml
  format: yaml
  label: Vermarco Selling API
  slug: vermarco-com-selling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-selling-api-openapi.yml
- filename: vermarco-com-verticals-api-openapi.yml
  format: yaml
  label: Vermarco Verticals API
  slug: vermarco-com-verticals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-verticals-api-openapi.yml
- filename: vermarco-com-wallet-api-openapi.yml
  format: yaml
  label: Vermarco Wallet API
  slug: vermarco-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-wallet-api-openapi.yml
- filename: vermarco-com-x402-api-openapi.yml
  format: yaml
  label: Vermarco X402 API
  slug: vermarco-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vermarco.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 23:59:35 2027 GMT
  host: vermarco.com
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
name: Vermarco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vermarco, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Vermarco
provider_slug: vermarco-com
slug: vermarco-com-domain-security
source_filename: vermarco-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vermarco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:59:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vermarco.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vermarco-com/security/vermarco-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Marketplace
- Artificial Intelligence
- Agents
- Vertical Marketplace
- Beta
---
