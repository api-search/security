---
api_specs:
- filename: opentweet-io-accounts-api-openapi.yml
  format: yaml
  label: OpenTweet Accounts API
  slug: opentweet-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-accounts-api-openapi.yml
- filename: opentweet-io-analytics-api-openapi.yml
  format: yaml
  label: OpenTweet Analytics API
  slug: opentweet-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-analytics-api-openapi.yml
- filename: opentweet-io-articles-api-openapi.yml
  format: yaml
  label: OpenTweet Articles API
  slug: opentweet-io-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-articles-api-openapi.yml
- filename: opentweet-io-cross-posting-api-openapi.yml
  format: yaml
  label: OpenTweet Cross Posting API
  slug: opentweet-io-cross-posting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-cross-posting-api-openapi.yml
- filename: opentweet-io-media-api-openapi.yml
  format: yaml
  label: OpenTweet Media API
  slug: opentweet-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-media-api-openapi.yml
- filename: opentweet-io-posts-api-openapi.yml
  format: yaml
  label: OpenTweet Posts API
  slug: opentweet-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-posts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opentweet.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 27 19:25:34 2027 GMT
  host: opentweet.io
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
name: OpenTweet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenTweet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: OpenTweet
provider_slug: opentweet-io
slug: opentweet-io-domain-security
source_filename: opentweet-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opentweet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:25:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: opentweet.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opentweet-io/security/opentweet-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Twitter
- X
- Scheduling
- Bluesky
- LinkedIn
- MCP
- AI Agents
- Content Automation
- Analytics
---
