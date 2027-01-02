---
api_specs:
- filename: reefapi-classifieds-second-hand-api-openapi.yml
  format: yaml
  label: ReefAPI Classifieds & Second-hand API
  slug: reefapi-classifieds-second-hand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-classifieds-second-hand-api-openapi.yml
- filename: reefapi-developer-tools-api-openapi.yml
  format: yaml
  label: ReefAPI Developer Tools API
  slug: reefapi-developer-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-developer-tools-api-openapi.yml
- filename: reefapi-e-commerce-marketplaces-api-openapi.yml
  format: yaml
  label: ReefAPI E-commerce & Marketplaces API
  slug: reefapi-e-commerce-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-e-commerce-marketplaces-api-openapi.yml
- filename: reefapi-finance-data-api-openapi.yml
  format: yaml
  label: ReefAPI Finance & Data API
  slug: reefapi-finance-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-finance-data-api-openapi.yml
- filename: reefapi-government-tenders-api-openapi.yml
  format: yaml
  label: ReefAPI Government & Tenders API
  slug: reefapi-government-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-government-tenders-api-openapi.yml
- filename: reefapi-jobs-hiring-api-openapi.yml
  format: yaml
  label: ReefAPI Jobs & Hiring API
  slug: reefapi-jobs-hiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-jobs-hiring-api-openapi.yml
- filename: reefapi-media-film-knowledge-api-openapi.yml
  format: yaml
  label: ReefAPI Media, Film & Knowledge API
  slug: reefapi-media-film-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-media-film-knowledge-api-openapi.yml
- filename: reefapi-other-api-openapi.yml
  format: yaml
  label: ReefAPI Other API
  slug: reefapi-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-other-api-openapi.yml
- filename: reefapi-real-estate-api-openapi.yml
  format: yaml
  label: ReefAPI Real Estate API
  slug: reefapi-real-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-real-estate-api-openapi.yml
- filename: reefapi-reputation-reviews-api-openapi.yml
  format: yaml
  label: ReefAPI Reputation & Reviews API
  slug: reefapi-reputation-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-reputation-reviews-api-openapi.yml
- filename: reefapi-search-seo-api-openapi.yml
  format: yaml
  label: ReefAPI Search & SEO API
  slug: reefapi-search-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-search-seo-api-openapi.yml
- filename: reefapi-social-media-api-openapi.yml
  format: yaml
  label: ReefAPI Social Media API
  slug: reefapi-social-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-social-media-api-openapi.yml
- filename: reefapi-travel-lodging-api-openapi.yml
  format: yaml
  label: ReefAPI Travel & Lodging API
  slug: reefapi-travel-lodging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-travel-lodging-api-openapi.yml
- filename: reefapi-utilities-ai-api-openapi.yml
  format: yaml
  label: ReefAPI Utilities & AI API
  slug: reefapi-utilities-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-utilities-ai-api-openapi.yml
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
  domain: reefapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 13:56:21 2027 GMT
  host: www.reefapi.com
  hsts: null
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
- cert_expires: Mar  1 13:56:21 2027 GMT
  host: reefapi.com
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
- cert_expires: Mar  1 13:56:21 2027 GMT
  host: api.reefapi.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ReefAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReefAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ReefAPI
provider_slug: reefapi
slug: reefapi-domain-security
source_filename: reefapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reefapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:56:21 2027 GMT\n  hsts: null\n- host: reefapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:56:21 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.reefapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:56:21 2027 GMT\n  hsts: null\ndomains:\n- domain: reefapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reefapi/security/reefapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Data
- Data Aggregation
- Web Scraping
- SERP
- E-Commerce
- Social Media
- Real Estate
- Job
- Travel
- News
- Finance
- Reviews
- Company Intelligence
- MCP
- Agent-Native
- REST
- OpenAPI
- llms.txt
- API Catalog
- Free Tier
- Credit
- Gateways
---
