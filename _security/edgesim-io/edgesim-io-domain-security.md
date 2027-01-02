---
api_specs:
- filename: edgesim-io-acp-api-openapi.yml
  format: yaml
  label: EDGeSIM Acp API
  slug: edgesim-io-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-acp-api-openapi.yml
- filename: edgesim-io-coverage-api-openapi.yml
  format: yaml
  label: EDGeSIM Coverage API
  slug: edgesim-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-coverage-api-openapi.yml
- filename: edgesim-io-mcp-api-openapi.yml
  format: yaml
  label: EDGeSIM MCP API
  slug: edgesim-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-mcp-api-openapi.yml
- filename: edgesim-io-order-api-openapi.yml
  format: yaml
  label: EDGeSIM Order API
  slug: edgesim-io-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-order-api-openapi.yml
- filename: edgesim-io-products-api-openapi.yml
  format: yaml
  label: EDGeSIM Products API
  slug: edgesim-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-products-api-openapi.yml
- filename: edgesim-io-quote-api-openapi.yml
  format: yaml
  label: EDGeSIM Quote API
  slug: edgesim-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-quote-api-openapi.yml
- filename: edgesim-io-refund-api-openapi.yml
  format: yaml
  label: EDGeSIM Refund API
  slug: edgesim-io-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-refund-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: edgesim.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 09:13:14 2027 GMT
  host: edgesim.io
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
name: EDGeSIM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EDGeSIM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EDGeSIM
provider_slug: edgesim-io
slug: edgesim-io-domain-security
source_filename: edgesim-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: edgesim.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 09:13:14 2027 GMT\n  hsts: false\ndomains:\n- domain: edgesim.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edgesim-io/security/edgesim-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- eSIM
- Travel
- Telecommunications
- Mobile Data
- E-Commerce
- MCP
- Agentic Commerce
---
