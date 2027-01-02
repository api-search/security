---
api_specs:
- filename: ssearch-cc-admin-api-openapi.yml
  format: yaml
  label: ssearch Admin API
  slug: ssearch-cc-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-admin-api-openapi.yml
- filename: ssearch-cc-agent-api-openapi.yml
  format: yaml
  label: ssearch Agent API
  slug: ssearch-cc-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-agent-api-openapi.yml
- filename: ssearch-cc-context-api-openapi.yml
  format: yaml
  label: ssearch Context API
  slug: ssearch-cc-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-context-api-openapi.yml
- filename: ssearch-cc-document-api-openapi.yml
  format: yaml
  label: ssearch Document API
  slug: ssearch-cc-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-document-api-openapi.yml
- filename: ssearch-cc-fetch-api-openapi.yml
  format: yaml
  label: ssearch Fetch API
  slug: ssearch-cc-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-fetch-api-openapi.yml
- filename: ssearch-cc-health-api-openapi.yml
  format: yaml
  label: ssearch Health API
  slug: ssearch-cc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-health-api-openapi.yml
- filename: ssearch-cc-internal-api-openapi.yml
  format: yaml
  label: ssearch Internal API
  slug: ssearch-cc-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-internal-api-openapi.yml
- filename: ssearch-cc-open-agent-search-api-openapi.yml
  format: yaml
  label: ssearch Open Agent Search API
  slug: ssearch-cc-open-agent-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-open-agent-search-api-openapi.yml
- filename: ssearch-cc-result-selected-api-openapi.yml
  format: yaml
  label: ssearch Result Selected API
  slug: ssearch-cc-result-selected-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-result-selected-api-openapi.yml
- filename: ssearch-cc-search-api-openapi.yml
  format: yaml
  label: ssearch Search API
  slug: ssearch-cc-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-search-api-openapi.yml
- filename: ssearch-cc-sources-api-openapi.yml
  format: yaml
  label: ssearch Sources API
  slug: ssearch-cc-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-sources-api-openapi.yml
- filename: ssearch-cc-trends-api-openapi.yml
  format: yaml
  label: ssearch Trends API
  slug: ssearch-cc-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssearch-cc/openapi/ssearch-cc-trends-api-openapi.yml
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
  domain: ssearch.cc
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 13:54:47 2027 GMT
  host: ssearch.cc
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 20:04:47 2027 GMT
  host: api.ssearch.cc
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ssearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ssearch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ssearch
provider_slug: ssearch-cc
slug: ssearch-cc-domain-security
source_filename: ssearch-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ssearch.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 13:54:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ssearch.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:04:47 2027 GMT\n  hsts: null\ndomains:\n- domain: ssearch.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ssearch-cc/security/ssearch-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Search
- Free
- No Sign Up
- Remote MCP
---
