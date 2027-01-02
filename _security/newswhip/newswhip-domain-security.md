---
api_specs:
- filename: newswhip-articles-api-openapi.yml
  format: yaml
  label: NewsWhip Articles API
  slug: newswhip-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-articles-api-openapi.yml
- filename: newswhip-articlesbyhrefs-api-openapi.yml
  format: yaml
  label: NewsWhip ArticlesByHrefs API
  slug: newswhip-articlesbyhrefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-articlesbyhrefs-api-openapi.yml
- filename: newswhip-fbinfluencers-api-openapi.yml
  format: yaml
  label: NewsWhip FbInfluencers API
  slug: newswhip-fbinfluencers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-fbinfluencers-api-openapi.yml
- filename: newswhip-fbposts-api-openapi.yml
  format: yaml
  label: NewsWhip FbPosts API
  slug: newswhip-fbposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-fbposts-api-openapi.yml
- filename: newswhip-local-api-openapi.yml
  format: yaml
  label: NewsWhip Local API
  slug: newswhip-local-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-local-api-openapi.yml
- filename: newswhip-publisher-api-openapi.yml
  format: yaml
  label: NewsWhip Publisher API
  slug: newswhip-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-publisher-api-openapi.yml
- filename: newswhip-region-api-openapi.yml
  format: yaml
  label: NewsWhip Region API
  slug: newswhip-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-region-api-openapi.yml
- filename: newswhip-search-api-openapi.yml
  format: yaml
  label: NewsWhip Search API
  slug: newswhip-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-search-api-openapi.yml
- filename: newswhip-stats-api-openapi.yml
  format: yaml
  label: NewsWhip Stats API
  slug: newswhip-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-stats-api-openapi.yml
- filename: newswhip-twitterinfluencers-api-openapi.yml
  format: yaml
  label: NewsWhip TwitterInfluencers API
  slug: newswhip-twitterinfluencers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newswhip/openapi/newswhip-twitterinfluencers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: newswhip.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar 14 23:39:23 2027 GMT
  host: newswhip.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 16:14:28 2027 GMT
  host: developer.newswhip.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: api.newswhip.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NewsWhip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NewsWhip, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NewsWhip
provider_slug: newswhip
slug: newswhip-domain-security
source_filename: newswhip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: newswhip.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:39:23 2027 GMT\n  hsts: false\n- host: developer.newswhip.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:14:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.newswhip.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: newswhip.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/newswhip/security/newswhip-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Media Intelligence
- Social Media Analytics
- News
- Content Analytics
- Engagement Data
- Predictive Analytics
- Media Monitoring
---
