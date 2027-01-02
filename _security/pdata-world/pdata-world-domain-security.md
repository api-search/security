---
api_specs:
- filename: pdata-world-compare-api-openapi.yml
  format: yaml
  label: pdata Compare API
  slug: pdata-world-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-compare-api-openapi.yml
- filename: pdata-world-countries-api-openapi.yml
  format: yaml
  label: pdata Countries API
  slug: pdata-world-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-countries-api-openapi.yml
- filename: pdata-world-discovery-api-openapi.yml
  format: yaml
  label: pdata Discovery API
  slug: pdata-world-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-discovery-api-openapi.yml
- filename: pdata-world-events-api-openapi.yml
  format: yaml
  label: pdata Events API
  slug: pdata-world-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-events-api-openapi.yml
- filename: pdata-world-health-api-openapi.yml
  format: yaml
  label: pdata Health API
  slug: pdata-world-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-health-api-openapi.yml
- filename: pdata-world-map-api-openapi.yml
  format: yaml
  label: pdata Map API
  slug: pdata-world-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-map-api-openapi.yml
- filename: pdata-world-markets-api-openapi.yml
  format: yaml
  label: pdata Markets API
  slug: pdata-world-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-markets-api-openapi.yml
- filename: pdata-world-news-api-openapi.yml
  format: yaml
  label: pdata News API
  slug: pdata-world-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-news-api-openapi.yml
- filename: pdata-world-search-api-openapi.yml
  format: yaml
  label: pdata Search API
  slug: pdata-world-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-search-api-openapi.yml
- filename: pdata-world-sitemap-api-openapi.yml
  format: yaml
  label: pdata Sitemap API
  slug: pdata-world-sitemap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-sitemap-api-openapi.yml
- filename: pdata-world-summary-api-openapi.yml
  format: yaml
  label: pdata Summary API
  slug: pdata-world-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-summary-api-openapi.yml
- filename: pdata-world-status-api-openapi.yml
  format: yaml
  label: pdata Status API
  slug: pdata-world-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-status-api-openapi.yml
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
  domain: pdata.world
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 19:07:11 2027 GMT
  host: pdata.world
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 13:20:54 2027 GMT
  host: api.pdata.world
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: pdata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pdata, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: pdata
provider_slug: pdata-world
slug: pdata-world-domain-security
source_filename: pdata-world-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdata.world\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 19:07:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pdata.world\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:20:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pdata.world\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdata-world/security/pdata-world-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Data
- Prediction-Market
- Finance
- MCP
- Open Data
---
