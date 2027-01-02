---
api_specs:
- filename: stockmarketscan-com-health-api-openapi.yml
  format: yaml
  label: StockMarketScan Health API
  slug: stockmarketscan-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-health-api-openapi.yml
- filename: stockmarketscan-com-market-breadth-api-openapi.yml
  format: yaml
  label: StockMarketScan Market Breadth API
  slug: stockmarketscan-com-market-breadth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-market-breadth-api-openapi.yml
- filename: stockmarketscan-com-options-flow-api-openapi.yml
  format: yaml
  label: StockMarketScan Options Flow API
  slug: stockmarketscan-com-options-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-options-flow-api-openapi.yml
- filename: stockmarketscan-com-patterns-api-openapi.yml
  format: yaml
  label: StockMarketScan Patterns API
  slug: stockmarketscan-com-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-patterns-api-openapi.yml
- filename: stockmarketscan-com-screeners-api-openapi.yml
  format: yaml
  label: StockMarketScan Screeners API
  slug: stockmarketscan-com-screeners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-screeners-api-openapi.yml
- filename: stockmarketscan-com-search-api-openapi.yml
  format: yaml
  label: StockMarketScan Search API
  slug: stockmarketscan-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-search-api-openapi.yml
- filename: stockmarketscan-com-stock-data-api-openapi.yml
  format: yaml
  label: StockMarketScan Stock Data API
  slug: stockmarketscan-com-stock-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-stock-data-api-openapi.yml
- filename: stockmarketscan-com-trends-api-openapi.yml
  format: yaml
  label: StockMarketScan Trends API
  slug: stockmarketscan-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-trends-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: mcp.stockmarketscan.com
    published: true
  dnssec: true
  dnssec_validated: false
  domain: stockmarketscan.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 21:38:29 2027 GMT
  host: stockmarketscan.com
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
name: StockMarketScan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StockMarketScan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: StockMarketScan
provider_slug: stockmarketscan-com
slug: stockmarketscan-com-domain-security
source_filename: stockmarketscan-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stockmarketscan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:38:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stockmarketscan.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.stockmarketscan.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/stockmarketscan-com/security/stockmarketscan-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Stock Screening
- Data
- Analytics
- Investment
---
