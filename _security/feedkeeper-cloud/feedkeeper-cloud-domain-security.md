---
api_specs:
- filename: feedkeeper-cloud-articles-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Articles API
  slug: feedkeeper-cloud-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-articles-api-openapi.yml
- filename: feedkeeper-cloud-devices-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Devices API
  slug: feedkeeper-cloud-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-devices-api-openapi.yml
- filename: feedkeeper-cloud-edition-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Edition API
  slug: feedkeeper-cloud-edition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-edition-api-openapi.yml
- filename: feedkeeper-cloud-folders-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Folders API
  slug: feedkeeper-cloud-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-folders-api-openapi.yml
- filename: feedkeeper-cloud-images-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Images API
  slug: feedkeeper-cloud-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-images-api-openapi.yml
- filename: feedkeeper-cloud-inbox-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Inbox API
  slug: feedkeeper-cloud-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-inbox-api-openapi.yml
- filename: feedkeeper-cloud-items-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Items API
  slug: feedkeeper-cloud-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-items-api-openapi.yml
- filename: feedkeeper-cloud-keywords-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Keywords API
  slug: feedkeeper-cloud-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-keywords-api-openapi.yml
- filename: feedkeeper-cloud-meta-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Meta API
  slug: feedkeeper-cloud-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-meta-api-openapi.yml
- filename: feedkeeper-cloud-nativepreferences-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Native Preferences API
  slug: feedkeeper-cloud-nativepreferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-nativepreferences-api-openapi.yml
- filename: feedkeeper-cloud-notes-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Notes API
  slug: feedkeeper-cloud-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-notes-api-openapi.yml
- filename: feedkeeper-cloud-subscriptions-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Subscriptions API
  slug: feedkeeper-cloud-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-subscriptions-api-openapi.yml
- filename: feedkeeper-cloud-sync-api-openapi.yml
  format: yaml
  label: FeedKeeper Cloud – News, Podcasts & YouTube Sync API
  slug: feedkeeper-cloud-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeper-cloud/openapi/feedkeeper-cloud-sync-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: feedkeeper.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 07:37:43 2027 GMT
  host: feedkeeper.cloud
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FeedKeeper Cloud – News, Podcasts & YouTube Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FeedKeeper Cloud – News, Podcasts & YouTube, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FeedKeeper Cloud – News, Podcasts & YouTube
provider_slug: feedkeeper-cloud
slug: feedkeeper-cloud-domain-security
source_filename: feedkeeper-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feedkeeper.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:37:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: feedkeeper.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feedkeeper-cloud/security/feedkeeper-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- News
- Podcasts
- YouTube
- Content Aggregation
---
