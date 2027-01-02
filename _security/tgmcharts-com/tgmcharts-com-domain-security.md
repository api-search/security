---
api_specs:
- filename: tgmcharts-com-charts-api-openapi.yml
  format: yaml
  label: TGMCharts Charts API
  slug: tgmcharts-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-charts-api-openapi.yml
- filename: tgmcharts-com-keys-api-openapi.yml
  format: yaml
  label: TGMCharts Keys API
  slug: tgmcharts-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-keys-api-openapi.yml
- filename: tgmcharts-com-mcp-api-openapi.yml
  format: yaml
  label: TGMCharts MCP API
  slug: tgmcharts-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-mcp-api-openapi.yml
- filename: tgmcharts-com-series-api-openapi.yml
  format: yaml
  label: TGMCharts Series API
  slug: tgmcharts-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-series-api-openapi.yml
- filename: tgmcharts-com-statements-api-openapi.yml
  format: yaml
  label: TGMCharts Statements API
  slug: tgmcharts-com-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-statements-api-openapi.yml
- filename: tgmcharts-com-summary-api-openapi.yml
  format: yaml
  label: TGMCharts Summary API
  slug: tgmcharts-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-summary-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tgmcharts.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 22:51:03 2027 GMT
  host: tgmcharts.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TGMCharts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TGMCharts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TGMCharts
provider_slug: tgmcharts-com
slug: tgmcharts-com-domain-security
source_filename: tgmcharts-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tgmcharts.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 22:51:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: tgmcharts.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tgmcharts-com/security/tgmcharts-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Stock Data
- Artificial Intelligence
- Investor
---
