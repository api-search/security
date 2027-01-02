---
api_specs:
- filename: tweetfeed-live-blocklist-api-openapi.yml
  format: yaml
  label: TweetFeed Blocklist API
  slug: tweetfeed-live-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-blocklist-api-openapi.yml
- filename: tweetfeed-live-campaigns-api-openapi.yml
  format: yaml
  label: TweetFeed Campaigns API
  slug: tweetfeed-live-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-campaigns-api-openapi.yml
- filename: tweetfeed-live-contributors-api-openapi.yml
  format: yaml
  label: TweetFeed Contributors API
  slug: tweetfeed-live-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-contributors-api-openapi.yml
- filename: tweetfeed-live-counts-api-openapi.yml
  format: yaml
  label: TweetFeed Counts API
  slug: tweetfeed-live-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-counts-api-openapi.yml
- filename: tweetfeed-live-ioc-api-openapi.yml
  format: yaml
  label: TweetFeed Ioc API
  slug: tweetfeed-live-ioc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-ioc-api-openapi.yml
- filename: tweetfeed-live-manifest-api-openapi.yml
  format: yaml
  label: TweetFeed Manifest API
  slug: tweetfeed-live-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-manifest-api-openapi.yml
- filename: tweetfeed-live-since-api-openapi.yml
  format: yaml
  label: TweetFeed Since API
  slug: tweetfeed-live-since-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-since-api-openapi.yml
- filename: tweetfeed-live-status-api-openapi.yml
  format: yaml
  label: TweetFeed Status API
  slug: tweetfeed-live-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-status-api-openapi.yml
- filename: tweetfeed-live-taxii2-api-openapi.yml
  format: yaml
  label: TweetFeed Taxii2 API
  slug: tweetfeed-live-taxii2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-taxii2-api-openapi.yml
- filename: tweetfeed-live-trends-api-openapi.yml
  format: yaml
  label: TweetFeed Trends API
  slug: tweetfeed-live-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-trends-api-openapi.yml
- filename: tweetfeed-live-tweetfeed-api-api-openapi.yml
  format: yaml
  label: TweetFeed TweetFeed API
  slug: tweetfeed-live-tweetfeed-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-tweetfeed-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tweetfeed.live
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 17:20:27 2027 GMT
  host: tweetfeed.live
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
- cert_expires: Mar  1 17:20:27 2027 GMT
  host: api.tweetfeed.live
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
name: TweetFeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TweetFeed, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TweetFeed
provider_slug: tweetfeed-live
slug: tweetfeed-live-domain-security
source_filename: tweetfeed-live-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tweetfeed.live\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:20:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tweetfeed.live\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:20:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tweetfeed.live\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tweetfeed-live/security/tweetfeed-live-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Threat Intelligence
- IOC Feeds
- Twitter / X
- Free Feed
- Threat Hunting
---
