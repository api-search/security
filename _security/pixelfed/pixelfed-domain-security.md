---
api_specs:
- filename: pixelfed-accounts-api-openapi.yml
  format: yaml
  label: Pixelfed Accounts API
  slug: pixelfed-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-accounts-api-openapi.yml
- filename: pixelfed-blocks-and-mutes-api-openapi.yml
  format: yaml
  label: Pixelfed Blocks and Mutes API
  slug: pixelfed-blocks-and-mutes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-blocks-and-mutes-api-openapi.yml
- filename: pixelfed-bookmarks-api-openapi.yml
  format: yaml
  label: Pixelfed Bookmarks API
  slug: pixelfed-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-bookmarks-api-openapi.yml
- filename: pixelfed-collections-api-openapi.yml
  format: yaml
  label: Pixelfed Collections API
  slug: pixelfed-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-collections-api-openapi.yml
- filename: pixelfed-direct-messages-api-openapi.yml
  format: yaml
  label: Pixelfed Direct Messages API
  slug: pixelfed-direct-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-direct-messages-api-openapi.yml
- filename: pixelfed-discovery-api-openapi.yml
  format: yaml
  label: Pixelfed Discovery API
  slug: pixelfed-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-discovery-api-openapi.yml
- filename: pixelfed-favourites-api-openapi.yml
  format: yaml
  label: Pixelfed Favourites API
  slug: pixelfed-favourites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-favourites-api-openapi.yml
- filename: pixelfed-follow-requests-api-openapi.yml
  format: yaml
  label: Pixelfed Follow Requests API
  slug: pixelfed-follow-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-follow-requests-api-openapi.yml
- filename: pixelfed-instance-api-openapi.yml
  format: yaml
  label: Pixelfed Instance API
  slug: pixelfed-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-instance-api-openapi.yml
- filename: pixelfed-lists-api-openapi.yml
  format: yaml
  label: Pixelfed Lists API
  slug: pixelfed-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-lists-api-openapi.yml
- filename: pixelfed-media-api-openapi.yml
  format: yaml
  label: Pixelfed Media API
  slug: pixelfed-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-media-api-openapi.yml
- filename: pixelfed-notifications-api-openapi.yml
  format: yaml
  label: Pixelfed Notifications API
  slug: pixelfed-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-notifications-api-openapi.yml
- filename: pixelfed-push-notifications-api-openapi.yml
  format: yaml
  label: Pixelfed Push Notifications API
  slug: pixelfed-push-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-push-notifications-api-openapi.yml
- filename: pixelfed-search-api-openapi.yml
  format: yaml
  label: Pixelfed Search API
  slug: pixelfed-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-search-api-openapi.yml
- filename: pixelfed-statuses-api-openapi.yml
  format: yaml
  label: Pixelfed Statuses API
  slug: pixelfed-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-statuses-api-openapi.yml
- filename: pixelfed-stories-api-openapi.yml
  format: yaml
  label: Pixelfed Stories API
  slug: pixelfed-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-stories-api-openapi.yml
- filename: pixelfed-timelines-api-openapi.yml
  format: yaml
  label: Pixelfed Timelines API
  slug: pixelfed-timelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelfed/openapi/pixelfed-timelines-api-openapi.yml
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
  domain: pixelfed.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 20:41:43 2027 GMT
  host: pixelfed.org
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
- cert_expires: Mar  5 14:38:51 2027 GMT
  host: docs.pixelfed.org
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pixelfed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixelfed, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pixelfed
provider_slug: pixelfed
slug: pixelfed-domain-security
source_filename: pixelfed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pixelfed.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:41:43 2027 GMT\n  hsts: false\n- host: docs.pixelfed.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:38:51 2027 GMT\n  hsts: false\ndomains:\n- domain: pixelfed.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixelfed/security/pixelfed-domain-security.yml
summary_line: TLSv1.3
tags:
- Fediverse
- ActivityPub
- Photo Sharing
- Social Media
- Open Source
- Decentralized
- Mastodon Compatible
- Federation
---
