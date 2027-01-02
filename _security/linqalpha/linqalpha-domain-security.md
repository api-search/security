---
api_specs:
- filename: linqalpha-briefing-api-openapi.yml
  format: yaml
  label: LinqAlpha Briefing API
  slug: linqalpha-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-briefing-api-openapi.yml
- filename: linqalpha-connectors-api-openapi.yml
  format: yaml
  label: LinqAlpha Connectors API
  slug: linqalpha-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-connectors-api-openapi.yml
- filename: linqalpha-data-api-openapi.yml
  format: yaml
  label: LinqAlpha Data API
  slug: linqalpha-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-data-api-openapi.yml
- filename: linqalpha-feedback-api-openapi.yml
  format: yaml
  label: LinqAlpha Feedback API
  slug: linqalpha-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-feedback-api-openapi.yml
- filename: linqalpha-mcp-api-openapi.yml
  format: yaml
  label: LinqAlpha MCP API
  slug: linqalpha-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-mcp-api-openapi.yml
- filename: linqalpha-rms-api-openapi.yml
  format: yaml
  label: LinqAlpha RMS API
  slug: linqalpha-rms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-rms-api-openapi.yml
- filename: linqalpha-search-api-openapi.yml
  format: yaml
  label: LinqAlpha Search API
  slug: linqalpha-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-search-api-openapi.yml
- filename: linqalpha-source-management-api-openapi.yml
  format: yaml
  label: LinqAlpha Source Management API
  slug: linqalpha-source-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-source-management-api-openapi.yml
- filename: linqalpha-status-api-openapi.yml
  format: yaml
  label: LinqAlpha Status API
  slug: linqalpha-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-status-api-openapi.yml
- filename: linqalpha-vault-api-openapi.yml
  format: yaml
  label: LinqAlpha Vault API
  slug: linqalpha-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-vault-api-openapi.yml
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
  domain: linqalpha.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar 11 02:35:17 2027 GMT
  host: linqalpha.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 01:26:49 2027 GMT
  host: docs.linqalpha.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: api.linqalpha.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LinqAlpha Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LinqAlpha, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LinqAlpha
provider_slug: linqalpha
slug: linqalpha-domain-security
source_filename: linqalpha-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linqalpha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 02:35:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.linqalpha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 01:26:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.linqalpha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: linqalpha.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linqalpha/security/linqalpha-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Investment Research
- Artificial Intelligence
- Agents
- Market Data
- Stocks
- Economic Data
- SEC Filings
- RAG
- MCP
---
