---
api_specs:
- filename: pagesnap-account-api-openapi.yml
  format: yaml
  label: Pagesnap Account API
  slug: pagesnap-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-account-api-openapi.yml
- filename: pagesnap-agents-api-openapi.yml
  format: yaml
  label: Pagesnap Agents API
  slug: pagesnap-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-agents-api-openapi.yml
- filename: pagesnap-billing-api-openapi.yml
  format: yaml
  label: Pagesnap Billing API
  slug: pagesnap-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-billing-api-openapi.yml
- filename: pagesnap-content-api-openapi.yml
  format: yaml
  label: Pagesnap Content API
  slug: pagesnap-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-content-api-openapi.yml
- filename: pagesnap-crawl-api-openapi.yml
  format: yaml
  label: Pagesnap Crawl API
  slug: pagesnap-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-crawl-api-openapi.yml
- filename: pagesnap-diff-api-openapi.yml
  format: yaml
  label: Pagesnap Diff API
  slug: pagesnap-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-diff-api-openapi.yml
- filename: pagesnap-discovery-api-openapi.yml
  format: yaml
  label: Pagesnap Discovery API
  slug: pagesnap-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-discovery-api-openapi.yml
- filename: pagesnap-monitors-api-openapi.yml
  format: yaml
  label: Pagesnap Monitors API
  slug: pagesnap-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-monitors-api-openapi.yml
- filename: pagesnap-status-api-openapi.yml
  format: yaml
  label: Pagesnap Status API
  slug: pagesnap-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-status-api-openapi.yml
- filename: pagesnap-support-api-openapi.yml
  format: yaml
  label: Pagesnap Support API
  slug: pagesnap-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-support-api-openapi.yml
- filename: pagesnap-x402-api-openapi.yml
  format: yaml
  label: Pagesnap X402 API
  slug: pagesnap-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagesnap/openapi/pagesnap-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sslip.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: pagesnap.142-93-197-141.sslip.io
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pagesnap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pagesnap, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pagesnap
provider_slug: pagesnap
slug: pagesnap-domain-security
source_filename: pagesnap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pagesnap.142-93-197-141.sslip.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sslip.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pagesnap/security/pagesnap-domain-security.yml
summary_line: DMARC
tags:
- Developer Tools
- Web Scraping
- Web to Markdown
- Screenshots
- PDF Generation
- Metadata Extraction
- MCP
- A2A
- x402
- AI Agents
- Content Extraction
- Structured Data
- Web Crawling
- Change Monitoring
- llms.txt
- Agentic Payments
- Software-as-a-Service
---
