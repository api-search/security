---
api_specs:
- filename: daily-dev-bookmarks-api-openapi.yml
  format: yaml
  label: daily-dev Bookmarks API
  slug: daily-dev-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-bookmarks-api-openapi.yml
- filename: daily-dev-custom-feeds-api-openapi.yml
  format: yaml
  label: daily-dev Custom Feeds API
  slug: daily-dev-custom-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-custom-feeds-api-openapi.yml
- filename: daily-dev-experiences-api-openapi.yml
  format: yaml
  label: daily-dev Experiences API
  slug: daily-dev-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-experiences-api-openapi.yml
- filename: daily-dev-feed-filters-api-openapi.yml
  format: yaml
  label: daily-dev Feed Filters API
  slug: daily-dev-feed-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-feed-filters-api-openapi.yml
- filename: daily-dev-feeds-api-openapi.yml
  format: yaml
  label: daily-dev Feeds API
  slug: daily-dev-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-feeds-api-openapi.yml
- filename: daily-dev-for-you-api-openapi.yml
  format: yaml
  label: daily-dev For You API
  slug: daily-dev-for-you-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-for-you-api-openapi.yml
- filename: daily-dev-notifications-api-openapi.yml
  format: yaml
  label: daily-dev Notifications API
  slug: daily-dev-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-notifications-api-openapi.yml
- filename: daily-dev-plugins-api-openapi.yml
  format: yaml
  label: daily-dev Plugins API
  slug: daily-dev-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-plugins-api-openapi.yml
- filename: daily-dev-posts-api-openapi.yml
  format: yaml
  label: daily-dev Posts API
  slug: daily-dev-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-posts-api-openapi.yml
- filename: daily-dev-profile-api-openapi.yml
  format: yaml
  label: daily-dev Profile API
  slug: daily-dev-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-profile-api-openapi.yml
- filename: daily-dev-recommend-api-openapi.yml
  format: yaml
  label: daily-dev Recommend API
  slug: daily-dev-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-recommend-api-openapi.yml
- filename: daily-dev-search-api-openapi.yml
  format: yaml
  label: daily-dev Search API
  slug: daily-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-search-api-openapi.yml
- filename: daily-dev-stack-api-openapi.yml
  format: yaml
  label: daily-dev Stack API
  slug: daily-dev-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-stack-api-openapi.yml
- filename: daily-dev-tags-api-openapi.yml
  format: yaml
  label: daily-dev Tags API
  slug: daily-dev-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-tags-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: daily.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 06:47:42 2027 GMT
  host: daily.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 20:37:58 2027 GMT
  host: api.daily.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: daily-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for daily-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: daily-dev
provider_slug: daily-dev
slug: daily-dev-domain-security
source_filename: daily-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: daily.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:47:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.daily.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 20:37:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: daily.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/daily-dev/security/daily-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Developer Tools
- News Aggregator
- Artificial Intelligence
- Community
---
