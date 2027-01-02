---
api_specs:
- filename: warpsearch-io-auth-api-openapi.yml
  format: yaml
  label: WarpSearch Auth API
  slug: warpsearch-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-auth-api-openapi.yml
- filename: warpsearch-io-collections-api-openapi.yml
  format: yaml
  label: WarpSearch Collections API
  slug: warpsearch-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-collections-api-openapi.yml
- filename: warpsearch-io-compat-api-openapi.yml
  format: yaml
  label: WarpSearch Compat API
  slug: warpsearch-io-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-compat-api-openapi.yml
- filename: warpsearch-io-count-api-openapi.yml
  format: yaml
  label: WarpSearch Count API
  slug: warpsearch-io-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-count-api-openapi.yml
- filename: warpsearch-io-graph-api-openapi.yml
  format: yaml
  label: WarpSearch Graph API
  slug: warpsearch-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-graph-api-openapi.yml
- filename: warpsearch-io-match-api-openapi.yml
  format: yaml
  label: WarpSearch Match API
  slug: warpsearch-io-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-match-api-openapi.yml
- filename: warpsearch-io-mcp-api-openapi.yml
  format: yaml
  label: WarpSearch MCP API
  slug: warpsearch-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-mcp-api-openapi.yml
- filename: warpsearch-io-openapi-yaml-api-openapi.yml
  format: yaml
  label: WarpSearch Openapi.yaml API
  slug: warpsearch-io-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-openapi-yaml-api-openapi.yml
- filename: warpsearch-io-search-api-openapi.yml
  format: yaml
  label: WarpSearch Search API
  slug: warpsearch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-search-api-openapi.yml
- filename: warpsearch-io-usage-api-openapi.yml
  format: yaml
  label: WarpSearch Usage API
  slug: warpsearch-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-usage-api-openapi.yml
- filename: warpsearch-io-warpsearch-gateway-search-api-api-openapi.yml
  format: yaml
  label: WarpSearch WarpSearch Gateway Search API
  slug: warpsearch-io-warpsearch-gateway-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-warpsearch-gateway-search-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: warpsearch.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: warpsearch.io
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
name: WarpSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WarpSearch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WarpSearch
provider_slug: warpsearch-io
slug: warpsearch-io-domain-security
source_filename: warpsearch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: warpsearch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: warpsearch.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warpsearch-io/security/warpsearch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- Artificial Intelligence
- Serverless
- Vectors
- Keyword
---
