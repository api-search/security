---
api_specs:
- filename: fetchgate-dev-buy-api-openapi.yml
  format: yaml
  label: Fetchgate Buy API
  slug: fetchgate-dev-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-buy-api-openapi.yml
- filename: fetchgate-dev-download-api-openapi.yml
  format: yaml
  label: Fetchgate Download API
  slug: fetchgate-dev-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-download-api-openapi.yml
- filename: fetchgate-dev-llms-txt-api-openapi.yml
  format: yaml
  label: Fetchgate Llms.txt API
  slug: fetchgate-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-llms-txt-api-openapi.yml
- filename: fetchgate-dev-mcp-api-openapi.yml
  format: yaml
  label: Fetchgate MCP API
  slug: fetchgate-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-mcp-api-openapi.yml
- filename: fetchgate-dev-meta-api-openapi.yml
  format: yaml
  label: Fetchgate Meta API
  slug: fetchgate-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-meta-api-openapi.yml
- filename: fetchgate-dev-openapi-json-api-openapi.yml
  format: yaml
  label: Fetchgate Openapi.json API
  slug: fetchgate-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-openapi-json-api-openapi.yml
- filename: fetchgate-dev-products-api-openapi.yml
  format: yaml
  label: Fetchgate Products API
  slug: fetchgate-dev-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-products-api-openapi.yml
- filename: fetchgate-dev-read-api-openapi.yml
  format: yaml
  label: Fetchgate Read API
  slug: fetchgate-dev-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-read-api-openapi.yml
- filename: fetchgate-dev-scan-api-openapi.yml
  format: yaml
  label: Fetchgate Scan API
  slug: fetchgate-dev-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-scan-api-openapi.yml
- filename: fetchgate-dev-token-api-openapi.yml
  format: yaml
  label: Fetchgate Token API
  slug: fetchgate-dev-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-token-api-openapi.yml
- filename: fetchgate-dev-x402-api-openapi.yml
  format: yaml
  label: Fetchgate X402 API
  slug: fetchgate-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchgate-dev/openapi/fetchgate-dev-x402-api-openapi.yml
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
  domain: fetchgate.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 07:18:20 2027 GMT
  host: fetchgate.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fetchgate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fetchgate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fetchgate
provider_slug: fetchgate-dev
slug: fetchgate-dev-domain-security
source_filename: fetchgate-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fetchgate.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 07:18:20 2027 GMT\n  hsts: false\ndomains:\n- domain: fetchgate.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fetchgate-dev/security/fetchgate-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Digital Goods
- Payments
- AI Agents
- Marketplace
---
