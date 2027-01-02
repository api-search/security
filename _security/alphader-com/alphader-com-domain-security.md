---
api_specs:
- filename: alphader-com-alphader-market-data-rest-api-api-openapi.yml
  format: yaml
  label: Alphader Alphader Market Data REST API
  slug: alphader-com-alphader-market-data-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-alphader-market-data-rest-api-api-openapi.yml
- filename: alphader-com-brief-api-openapi.yml
  format: yaml
  label: Alphader Brief API
  slug: alphader-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-brief-api-openapi.yml
- filename: alphader-com-catalog-api-openapi.yml
  format: yaml
  label: Alphader Catalog API
  slug: alphader-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-catalog-api-openapi.yml
- filename: alphader-com-endpoints-api-openapi.yml
  format: yaml
  label: Alphader Endpoints API
  slug: alphader-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-endpoints-api-openapi.yml
- filename: alphader-com-health-api-openapi.yml
  format: yaml
  label: Alphader Health API
  slug: alphader-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-health-api-openapi.yml
- filename: alphader-com-llms-txt-api-openapi.yml
  format: yaml
  label: Alphader Llms.txt API
  slug: alphader-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-llms-txt-api-openapi.yml
- filename: alphader-com-mcp-api-openapi.yml
  format: yaml
  label: Alphader MCP API
  slug: alphader-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-mcp-api-openapi.yml
- filename: alphader-com-openapi-json-api-openapi.yml
  format: yaml
  label: Alphader Openapi.json API
  slug: alphader-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-openapi-json-api-openapi.yml
- filename: alphader-com-series-api-openapi.yml
  format: yaml
  label: Alphader Series API
  slug: alphader-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-series-api-openapi.yml
- filename: alphader-com-views-api-openapi.yml
  format: yaml
  label: Alphader Views API
  slug: alphader-com-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-views-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alphader.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar 19 15:17:38 2027 GMT
  host: alphader.com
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
name: Alphader Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alphader, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Alphader
provider_slug: alphader-com
slug: alphader-com-domain-security
source_filename: alphader-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alphader.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 15:17:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: alphader.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alphader-com/security/alphader-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Derivatives
- Options
- Perpetuals
- Futures
- Market Data
- Volatility
- Analytics
- REST API
- MCP
- Trading
---
