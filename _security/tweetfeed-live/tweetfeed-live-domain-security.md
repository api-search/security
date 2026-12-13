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
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: tweetfeed.live
  spf: true
hosts:
- cert_expires: Jan  1 13:49:43 2027 GMT
  host: tweetfeed.live
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TweetFeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TweetFeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TweetFeed
provider_slug: tweetfeed-live
slug: tweetfeed-live-domain-security
source_filename: tweetfeed-live-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tweetfeed.live\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 13:49:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tweetfeed.live\n  dnssec: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tweetfeed-live/security/tweetfeed-live-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Threat Intelligence
- IOC Feeds
- Twitter / X
- Free Feed
- Threat Hunting
---
