---
api_specs:
- filename: casafari-alerts-api-feeds-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform Alerts API Feeds API
  slug: casafari-alerts-api-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-alerts-api-feeds-api-openapi.yml
- filename: casafari-alerts-api-webhooks-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform Alerts API Webhooks API
  slug: casafari-alerts-api-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-alerts-api-webhooks-api-openapi.yml
- filename: casafari-api-alerts-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform API Alerts API
  slug: casafari-api-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-api-alerts-api-openapi.yml
- filename: casafari-api-comparables-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform API Comparables API
  slug: casafari-api-comparables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-api-comparables-api-openapi.yml
- filename: casafari-api-properties-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform API Properties API
  slug: casafari-api-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-api-properties-api-openapi.yml
- filename: casafari-api-references-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform API References API
  slug: casafari-api-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-api-references-api-openapi.yml
- filename: casafari-api-valuation-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform API Valuation API
  slug: casafari-api-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-api-valuation-api-openapi.yml
- filename: casafari-market-analytics-api-analysis-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform Market Analytics API Analysis API
  slug: casafari-market-analytics-api-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-market-analytics-api-analysis-api-openapi.yml
- filename: casafari-market-analytics-api-distributions-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform Market Analytics API Distributions API
  slug: casafari-market-analytics-api-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-market-analytics-api-distributions-api-openapi.yml
- filename: casafari-market-analytics-api-time-series-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform market-analytics-api---time series API
  slug: casafari-market-analytics-api-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-market-analytics-api-time-series-api-openapi.yml
- filename: casafari-user-management-authentication-api-openapi.yml
  format: yaml
  label: Casafari API and MCP Platform User Management Authentication API
  slug: casafari-user-management-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casafari/openapi/casafari-user-management-authentication-api-openapi.yml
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
      target: developers.casafari.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: casafari.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 10 06:37:08 2027 GMT
  host: www.casafari.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 20:35:53 2027 GMT
  host: docs.api.casafari.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 06:37:08 2027 GMT
  host: api.casafari.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Casafari API and MCP Platform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Casafari API and MCP Platform, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Casafari API and MCP Platform
provider_slug: casafari
slug: casafari-domain-security
source_filename: casafari-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.casafari.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:37:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.api.casafari.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:35:53 2027 GMT\n  hsts: null\n- host: api.casafari.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:37:08 2027 GMT\n  hsts: null\ndomains:\n- domain: casafari.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n  \
  \  index:\n    - target: developers.casafari.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/casafari/security/casafari-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Real Estate Data
- Property Sourcing
- Valuation
- Market Analytics
- CRM
- Real Estate Software
---
