---
api_specs:
- filename: fetcher-sh-app-store-api-openapi.yml
  format: yaml
  label: fetcher-sh App Store API
  slug: fetcher-sh-app-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-app-store-api-openapi.yml
- filename: fetcher-sh-google-maps-api-openapi.yml
  format: yaml
  label: fetcher-sh Google Maps API
  slug: fetcher-sh-google-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-google-maps-api-openapi.yml
- filename: fetcher-sh-google-news-api-openapi.yml
  format: yaml
  label: fetcher-sh Google News API
  slug: fetcher-sh-google-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-google-news-api-openapi.yml
- filename: fetcher-sh-google-play-api-openapi.yml
  format: yaml
  label: fetcher-sh Google Play API
  slug: fetcher-sh-google-play-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-google-play-api-openapi.yml
- filename: fetcher-sh-google-search-api-openapi.yml
  format: yaml
  label: fetcher-sh Google Search API
  slug: fetcher-sh-google-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-google-search-api-openapi.yml
- filename: fetcher-sh-instagram-api-openapi.yml
  format: yaml
  label: fetcher-sh Instagram API
  slug: fetcher-sh-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-instagram-api-openapi.yml
- filename: fetcher-sh-reddit-api-openapi.yml
  format: yaml
  label: fetcher-sh Reddit API
  slug: fetcher-sh-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-reddit-api-openapi.yml
- filename: fetcher-sh-tiktok-api-openapi.yml
  format: yaml
  label: fetcher-sh Tik Tok API
  slug: fetcher-sh-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-tiktok-api-openapi.yml
- filename: fetcher-sh-twitter-x-api-openapi.yml
  format: yaml
  label: fetcher-sh Twitter / X API
  slug: fetcher-sh-twitter-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-twitter-x-api-openapi.yml
- filename: fetcher-sh-yelp-api-openapi.yml
  format: yaml
  label: fetcher-sh Yelp API
  slug: fetcher-sh-yelp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-yelp-api-openapi.yml
- filename: fetcher-sh-youtube-api-openapi.yml
  format: yaml
  label: fetcher-sh YouTube API
  slug: fetcher-sh-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetcher-sh/openapi/fetcher-sh-youtube-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      - h2
      - h3
      target: fetcher.sh
    published: true
  dnssec: true
  dnssec_validated: true
  domain: fetcher.sh
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 16:39:06 2027 GMT
  host: fetcher.sh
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
- cert_expires: Feb  1 19:16:12 2027 GMT
  host: appstore.fetcher.sh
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
- cert_expires: Feb  1 15:48:57 2027 GMT
  host: google-maps.fetcher.sh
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: fetcher-sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fetcher-sh, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: fetcher-sh
provider_slug: fetcher-sh
slug: fetcher-sh-domain-security
source_filename: fetcher-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fetcher.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 16:39:06 2027 GMT\n  hsts: false\n- host: appstore.fetcher.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:16:12 2027 GMT\n  hsts: false\n- host: google-maps.fetcher.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 15:48:57 2027 GMT\n  hsts: false\ndomains:\n- domain: fetcher.sh\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: fetcher.sh\n      alpn:\n      - mcp\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/fetcher-sh/security/fetcher-sh-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Web Data
- API Aggregation
- No Auth
- Pay-per-call
- MCP
---
