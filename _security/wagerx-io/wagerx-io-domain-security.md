---
api_specs:
- filename: wagerx-io-a2a-api-openapi.yml
  format: yaml
  label: WagerX A2a API
  slug: wagerx-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagerx-io/openapi/wagerx-io-a2a-api-openapi.yml
- filename: wagerx-io-audit-api-openapi.yml
  format: yaml
  label: WagerX Audit API
  slug: wagerx-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagerx-io/openapi/wagerx-io-audit-api-openapi.yml
- filename: wagerx-io-mcp-api-openapi.yml
  format: yaml
  label: WagerX MCP API
  slug: wagerx-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagerx-io/openapi/wagerx-io-mcp-api-openapi.yml
- filename: wagerx-io-news-api-openapi.yml
  format: yaml
  label: WagerX News API
  slug: wagerx-io-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagerx-io/openapi/wagerx-io-news-api-openapi.yml
- filename: wagerx-io-regulatory-intel-api-openapi.yml
  format: yaml
  label: WagerX Regulatory Intel API
  slug: wagerx-io-regulatory-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagerx-io/openapi/wagerx-io-regulatory-intel-api-openapi.yml
- filename: wagerx-io-slot-index-api-openapi.yml
  format: yaml
  label: WagerX Slot Index API
  slug: wagerx-io-slot-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagerx-io/openapi/wagerx-io-slot-index-api-openapi.yml
- filename: wagerx-io-trump-index-api-openapi.yml
  format: yaml
  label: WagerX Trump Index API
  slug: wagerx-io-trump-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagerx-io/openapi/wagerx-io-trump-index-api-openapi.yml
- filename: wagerx-io-well-known-api-openapi.yml
  format: yaml
  label: WagerX .well Known API
  slug: wagerx-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagerx-io/openapi/wagerx-io-well-known-api-openapi.yml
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
  domain: wagerx.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 12:45:58 2027 GMT
  host: wagerx.io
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
name: WagerX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WagerX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: WagerX
provider_slug: wagerx-io
slug: wagerx-io-domain-security
source_filename: wagerx-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wagerx.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 12:45:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wagerx.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wagerx-io/security/wagerx-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Gambling
- iGaming
- Casinos
- Regulatory Intelligence
- Compliance
- Cryptocurrency
- Agents
- MCP
- A2A
- Research
---
