---
api_specs:
- filename: searchdataapi-com-bluesky-public-xrpc-api-openapi.yml
  format: yaml
  label: SearchData API Bluesky Public XRPC API
  slug: searchdataapi-com-bluesky-public-xrpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-bluesky-public-xrpc-api-openapi.yml
- filename: searchdataapi-com-duckduckgo-direct-api-openapi.yml
  format: yaml
  label: SearchData API DuckDuckGo Direct API
  slug: searchdataapi-com-duckduckgo-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-duckduckgo-direct-api-openapi.yml
- filename: searchdataapi-com-google-trends-api-openapi.yml
  format: yaml
  label: SearchData API Google Trends API
  slug: searchdataapi-com-google-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-google-trends-api-openapi.yml
- filename: searchdataapi-com-real-time-news-wire-api-openapi.yml
  format: yaml
  label: SearchData API Real-Time News Wire API
  slug: searchdataapi-com-real-time-news-wire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-real-time-news-wire-api-openapi.yml
- filename: searchdataapi-com-search-trends-velocity-api-openapi.yml
  format: yaml
  label: SearchData API Search Trends & Velocity API
  slug: searchdataapi-com-search-trends-velocity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-search-trends-velocity-api-openapi.yml
- filename: searchdataapi-com-typeahead-autocomplete-api-openapi.yml
  format: yaml
  label: SearchData API Typeahead Autocomplete API
  slug: searchdataapi-com-typeahead-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-typeahead-autocomplete-api-openapi.yml
- filename: searchdataapi-com-web-search-serp-api-openapi.yml
  format: yaml
  label: SearchData API Web Search & SERP API
  slug: searchdataapi-com-web-search-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-web-search-serp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: searchdataapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 05:22:33 2027 GMT
  host: searchdataapi.com
  hsts: false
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
name: SearchData API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SearchData API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SearchData API
provider_slug: searchdataapi-com
slug: searchdataapi-com-domain-security
source_filename: searchdataapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: searchdataapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:22:33 2027 GMT\n  hsts: false\ndomains:\n- domain: searchdataapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/searchdataapi-com/security/searchdataapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Search
- SERP
- Google Trends
- News
- Autocomplete
- MCP
- AI Agents
- RAG
- SEO
- x402
---
