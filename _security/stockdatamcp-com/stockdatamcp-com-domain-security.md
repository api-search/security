---
api_specs:
- filename: stockdatamcp-com-earnings-api-openapi.yml
  format: yaml
  label: Stock Data MCP Earnings API
  slug: stockdatamcp-com-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-earnings-api-openapi.yml
- filename: stockdatamcp-com-feedback-api-openapi.yml
  format: yaml
  label: Stock Data MCP Feedback API
  slug: stockdatamcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-feedback-api-openapi.yml
- filename: stockdatamcp-com-filings-api-openapi.yml
  format: yaml
  label: Stock Data MCP Filings API
  slug: stockdatamcp-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-filings-api-openapi.yml
- filename: stockdatamcp-com-funds-api-openapi.yml
  format: yaml
  label: Stock Data MCP Funds API
  slug: stockdatamcp-com-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-funds-api-openapi.yml
- filename: stockdatamcp-com-insider-api-openapi.yml
  format: yaml
  label: Stock Data MCP Insider API
  slug: stockdatamcp-com-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-insider-api-openapi.yml
- filename: stockdatamcp-com-stocks-api-openapi.yml
  format: yaml
  label: Stock Data MCP Stocks API
  slug: stockdatamcp-com-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-stocks-api-openapi.yml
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
  domain: stockdatamcp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 15:51:56 2027 GMT
  host: stockdatamcp.com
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
name: Stock Data MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stock Data MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Stock Data MCP
provider_slug: stockdatamcp-com
slug: stockdatamcp-com-domain-security
source_filename: stockdatamcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stockdatamcp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:51:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: stockdatamcp.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stockdatamcp-com/security/stockdatamcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Finance
- Stock Data
- AI Integration
---
