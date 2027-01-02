---
api_specs:
- filename: demopage-io-account-api-openapi.yml
  format: yaml
  label: DemoPage Account API
  slug: demopage-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-account-api-openapi.yml
- filename: demopage-io-connections-api-openapi.yml
  format: yaml
  label: DemoPage Connections API
  slug: demopage-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-connections-api-openapi.yml
- filename: demopage-io-d-api-openapi.yml
  format: yaml
  label: DemoPage D API
  slug: demopage-io-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-d-api-openapi.yml
- filename: demopage-io-demos-api-openapi.yml
  format: yaml
  label: DemoPage Demos API
  slug: demopage-io-demos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-demos-api-openapi.yml
- filename: demopage-io-events-api-openapi.yml
  format: yaml
  label: DemoPage Events API
  slug: demopage-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-events-api-openapi.yml
- filename: demopage-io-leads-api-openapi.yml
  format: yaml
  label: DemoPage Leads API
  slug: demopage-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-leads-api-openapi.yml
- filename: demopage-io-mcp-api-openapi.yml
  format: yaml
  label: DemoPage MCP API
  slug: demopage-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-mcp-api-openapi.yml
- filename: demopage-io-members-api-openapi.yml
  format: yaml
  label: DemoPage Members API
  slug: demopage-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-members-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      - http/1.1
      target: demopage.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: demopage.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 01:25:45 2027 GMT
  host: demopage.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DemoPage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DemoPage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: DemoPage
provider_slug: demopage-io
slug: demopage-io-domain-security
source_filename: demopage-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: demopage.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 01:25:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: demopage.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: demopage.io\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/demopage-io/security/demopage-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Product Demos
- Sales
- Lead Generation
- Software-as-a-Service
- MCP
---
