---
api_specs:
- filename: nordic-financial-news-articles-api-openapi.yml
  format: yaml
  label: Nordic Financial News Articles API
  slug: nordic-financial-news-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-articles-api-openapi.yml
- filename: nordic-financial-news-calendar-events-api-openapi.yml
  format: yaml
  label: Nordic Financial News Calendar Events API
  slug: nordic-financial-news-calendar-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-calendar-events-api-openapi.yml
- filename: nordic-financial-news-categories-api-openapi.yml
  format: yaml
  label: Nordic Financial News Categories API
  slug: nordic-financial-news-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-categories-api-openapi.yml
- filename: nordic-financial-news-companies-api-openapi.yml
  format: yaml
  label: Nordic Financial News Companies API
  slug: nordic-financial-news-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-companies-api-openapi.yml
- filename: nordic-financial-news-countries-api-openapi.yml
  format: yaml
  label: Nordic Financial News Countries API
  slug: nordic-financial-news-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-countries-api-openapi.yml
- filename: nordic-financial-news-event-types-api-openapi.yml
  format: yaml
  label: Nordic Financial News Event Types API
  slug: nordic-financial-news-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-event-types-api-openapi.yml
- filename: nordic-financial-news-events-api-openapi.yml
  format: yaml
  label: Nordic Financial News Events API
  slug: nordic-financial-news-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-events-api-openapi.yml
- filename: nordic-financial-news-exchanges-api-openapi.yml
  format: yaml
  label: Nordic Financial News Exchanges API
  slug: nordic-financial-news-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-exchanges-api-openapi.yml
- filename: nordic-financial-news-health-api-openapi.yml
  format: yaml
  label: Nordic Financial News Health API
  slug: nordic-financial-news-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-health-api-openapi.yml
- filename: nordic-financial-news-indices-api-openapi.yml
  format: yaml
  label: Nordic Financial News Indices API
  slug: nordic-financial-news-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-indices-api-openapi.yml
- filename: nordic-financial-news-meta-api-openapi.yml
  format: yaml
  label: Nordic Financial News Meta API
  slug: nordic-financial-news-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-meta-api-openapi.yml
- filename: nordic-financial-news-search-api-openapi.yml
  format: yaml
  label: Nordic Financial News Search API
  slug: nordic-financial-news-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-search-api-openapi.yml
- filename: nordic-financial-news-sources-api-openapi.yml
  format: yaml
  label: Nordic Financial News Sources API
  slug: nordic-financial-news-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-sources-api-openapi.yml
- filename: nordic-financial-news-stories-api-openapi.yml
  format: yaml
  label: Nordic Financial News Stories API
  slug: nordic-financial-news-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-stories-api-openapi.yml
- filename: nordic-financial-news-watchlists-api-openapi.yml
  format: yaml
  label: Nordic Financial News Watchlists API
  slug: nordic-financial-news-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-watchlists-api-openapi.yml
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
  domain: nordicfinancialnews.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 10 16:40:57 2027 GMT
  host: nordicfinancialnews.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 28 18:38:36 2027 GMT
  host: docs.nordicfinancialnews.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nordic Financial News Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nordic Financial News, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nordic Financial News
provider_slug: nordic-financial-news
slug: nordic-financial-news-domain-security
source_filename: nordic-financial-news-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nordicfinancialnews.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 16:40:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.nordicfinancialnews.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:38:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nordicfinancialnews.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/nordic-financial-news/security/nordic-financial-news-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial News
- Nordic
- Market Data
- Financial Calendar
- MCP
- News API
---
