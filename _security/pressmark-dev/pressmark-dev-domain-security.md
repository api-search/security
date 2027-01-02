---
api_specs:
- filename: pressmark-dev-auth-api-openapi.yml
  format: yaml
  label: Pressmark Auth API
  slug: pressmark-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-auth-api-openapi.yml
- filename: pressmark-dev-copilot-api-openapi.yml
  format: yaml
  label: Pressmark Copilot API
  slug: pressmark-dev-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-copilot-api-openapi.yml
- filename: pressmark-dev-feedback-api-openapi.yml
  format: yaml
  label: Pressmark Feedback API
  slug: pressmark-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-feedback-api-openapi.yml
- filename: pressmark-dev-generate-api-openapi.yml
  format: yaml
  label: Pressmark Generate API
  slug: pressmark-dev-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-generate-api-openapi.yml
- filename: pressmark-dev-lifecycle-api-openapi.yml
  format: yaml
  label: Pressmark Lifecycle API
  slug: pressmark-dev-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-lifecycle-api-openapi.yml
- filename: pressmark-dev-preview-api-openapi.yml
  format: yaml
  label: Pressmark Preview API
  slug: pressmark-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-preview-api-openapi.yml
- filename: pressmark-dev-pricing-api-openapi.yml
  format: yaml
  label: Pressmark Pricing API
  slug: pressmark-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-pricing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pressmark.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 11:56:53 2027 GMT
  host: pressmark.dev
  hsts: true
  hsts_max_age: 63072000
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
name: Pressmark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pressmark, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Pressmark
provider_slug: pressmark-dev
slug: pressmark-dev-domain-security
source_filename: pressmark-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pressmark.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 11:56:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pressmark.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pressmark-dev/security/pressmark-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- PDF Generation
- Documents
- Invoicing
- Contracts
- Real Estate
- MCP
- AI Agents
---
