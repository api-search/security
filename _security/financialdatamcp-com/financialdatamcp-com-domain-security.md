---
api_specs:
- filename: financialdatamcp-com-earnings-api-openapi.yml
  format: yaml
  label: Financial Data MCP Earnings API
  slug: financialdatamcp-com-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-earnings-api-openapi.yml
- filename: financialdatamcp-com-feedback-api-openapi.yml
  format: yaml
  label: Financial Data MCP Feedback API
  slug: financialdatamcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-feedback-api-openapi.yml
- filename: financialdatamcp-com-filings-api-openapi.yml
  format: yaml
  label: Financial Data MCP Filings API
  slug: financialdatamcp-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-filings-api-openapi.yml
- filename: financialdatamcp-com-funds-api-openapi.yml
  format: yaml
  label: Financial Data MCP Funds API
  slug: financialdatamcp-com-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-funds-api-openapi.yml
- filename: financialdatamcp-com-fx-api-openapi.yml
  format: yaml
  label: Financial Data MCP Fx API
  slug: financialdatamcp-com-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-fx-api-openapi.yml
- filename: financialdatamcp-com-insider-api-openapi.yml
  format: yaml
  label: Financial Data MCP Insider API
  slug: financialdatamcp-com-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-insider-api-openapi.yml
- filename: financialdatamcp-com-macro-api-openapi.yml
  format: yaml
  label: Financial Data MCP Macro API
  slug: financialdatamcp-com-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-macro-api-openapi.yml
- filename: financialdatamcp-com-opendata-api-openapi.yml
  format: yaml
  label: Financial Data MCP Opendata API
  slug: financialdatamcp-com-opendata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-opendata-api-openapi.yml
- filename: financialdatamcp-com-prediction-api-openapi.yml
  format: yaml
  label: Financial Data MCP Prediction API
  slug: financialdatamcp-com-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-prediction-api-openapi.yml
- filename: financialdatamcp-com-registry-api-openapi.yml
  format: yaml
  label: Financial Data MCP Registry API
  slug: financialdatamcp-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-registry-api-openapi.yml
- filename: financialdatamcp-com-stocks-api-openapi.yml
  format: yaml
  label: Financial Data MCP Stocks API
  slug: financialdatamcp-com-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialdatamcp-com/openapi/financialdatamcp-com-stocks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: financialdatamcp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 01:08:36 2027 GMT
  host: financialdatamcp.com
  hsts: true
  hsts_max_age: 15552000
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
name: Financial Data MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Financial Data MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Financial Data MCP
provider_slug: financialdatamcp-com
slug: financialdatamcp-com-domain-security
source_filename: financialdatamcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: financialdatamcp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:08:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: financialdatamcp.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/financialdatamcp-com/security/financialdatamcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Market Data
- Financial Data
- Exchange Rates
- Prediction Markets
---
