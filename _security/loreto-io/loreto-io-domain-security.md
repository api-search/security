---
api_specs:
- filename: loreto-io-admin-api-openapi.yml
  format: yaml
  label: Loreto Admin API
  slug: loreto-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-admin-api-openapi.yml
- filename: loreto-io-developer-portal-api-openapi.yml
  format: yaml
  label: Loreto Developer Portal API
  slug: loreto-io-developer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-developer-portal-api-openapi.yml
- filename: loreto-io-discovery-api-openapi.yml
  format: yaml
  label: Loreto Discovery API
  slug: loreto-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-discovery-api-openapi.yml
- filename: loreto-io-guide-api-openapi.yml
  format: yaml
  label: Loreto Guide API
  slug: loreto-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-guide-api-openapi.yml
- filename: loreto-io-harness-x402-api-openapi.yml
  format: yaml
  label: Loreto Harness X402 API
  slug: loreto-io-harness-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-harness-x402-api-openapi.yml
- filename: loreto-io-magazine-api-openapi.yml
  format: yaml
  label: Loreto Magazine API
  slug: loreto-io-magazine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-magazine-api-openapi.yml
- filename: loreto-io-manifest-api-openapi.yml
  format: yaml
  label: Loreto Manifest API
  slug: loreto-io-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-manifest-api-openapi.yml
- filename: loreto-io-restaurants-api-openapi.yml
  format: yaml
  label: Loreto Restaurants API
  slug: loreto-io-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-restaurants-api-openapi.yml
- filename: loreto-io-scripts-api-openapi.yml
  format: yaml
  label: Loreto Scripts API
  slug: loreto-io-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-scripts-api-openapi.yml
- filename: loreto-io-skills-api-openapi.yml
  format: yaml
  label: Loreto Skills API
  slug: loreto-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-skills-api-openapi.yml
- filename: loreto-io-tracking-api-openapi.yml
  format: yaml
  label: Loreto Tracking API
  slug: loreto-io-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-tracking-api-openapi.yml
- filename: loreto-io-webhooks-api-openapi.yml
  format: yaml
  label: Loreto Webhooks API
  slug: loreto-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-webhooks-api-openapi.yml
- filename: loreto-io-x402-demo-api-openapi.yml
  format: yaml
  label: Loreto X402 Demo API
  slug: loreto-io-x402-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-x402-demo-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loreto.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 03:08:35 2027 GMT
  host: loreto.io
  hsts: true
  hsts_max_age: 31536000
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
name: Loreto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loreto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Loreto
provider_slug: loreto-io
slug: loreto-io-domain-security
source_filename: loreto-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loreto.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:08:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: loreto.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loreto-io/security/loreto-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Agent Skills
- AI Coding Agents
- Claude Code
- MCP
- x402
- Developer Tools
- Restaurant
- Africa
---
