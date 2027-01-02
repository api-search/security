---
api_specs:
- filename: arena-actions-api-openapi.yml
  format: yaml
  label: Arena Actions API
  slug: arena-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-actions-api-openapi.yml
- filename: arena-analytics-api-openapi.yml
  format: yaml
  label: Arena Analytics API
  slug: arena-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-analytics-api-openapi.yml
- filename: arena-authentication-api-openapi.yml
  format: yaml
  label: Arena Authentication API
  slug: arena-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-authentication-api-openapi.yml
- filename: arena-bans-api-openapi.yml
  format: yaml
  label: Arena Bans API
  slug: arena-bans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-bans-api-openapi.yml
- filename: arena-blogs-api-openapi.yml
  format: yaml
  label: Arena Blogs API
  slug: arena-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-blogs-api-openapi.yml
- filename: arena-channels-api-openapi.yml
  format: yaml
  label: Arena Channels API
  slug: arena-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-channels-api-openapi.yml
- filename: arena-chats-api-openapi.yml
  format: yaml
  label: Arena Chats API
  slug: arena-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-chats-api-openapi.yml
- filename: arena-commerce-ais-api-openapi.yml
  format: yaml
  label: Arena Commerce Ais API
  slug: arena-commerce-ais-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-commerce-ais-api-openapi.yml
- filename: arena-content-manager-api-openapi.yml
  format: yaml
  label: Arena Content Manager API
  slug: arena-content-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-content-manager-api-openapi.yml
- filename: arena-dashboard-users-api-openapi.yml
  format: yaml
  label: Arena Dashboard Users API
  slug: arena-dashboard-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-dashboard-users-api-openapi.yml
- filename: arena-message-reports-api-openapi.yml
  format: yaml
  label: Arena Message Reports API
  slug: arena-message-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-message-reports-api-openapi.yml
- filename: arena-messages-api-openapi.yml
  format: yaml
  label: Arena Messages API
  slug: arena-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-messages-api-openapi.yml
- filename: arena-moderators-api-openapi.yml
  format: yaml
  label: Arena Moderators API
  slug: arena-moderators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-moderators-api-openapi.yml
- filename: arena-organizations-api-openapi.yml
  format: yaml
  label: Arena Organizations API
  slug: arena-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-organizations-api-openapi.yml
- filename: arena-poll-api-openapi.yml
  format: yaml
  label: Arena Poll API
  slug: arena-poll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-poll-api-openapi.yml
- filename: arena-posts-api-openapi.yml
  format: yaml
  label: Arena Posts API
  slug: arena-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-posts-api-openapi.yml
- filename: arena-profanities-api-openapi.yml
  format: yaml
  label: Arena Profanities API
  slug: arena-profanities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-profanities-api-openapi.yml
- filename: arena-public-api-openapi.yml
  format: yaml
  label: Arena Public API
  slug: arena-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-public-api-openapi.yml
- filename: arena-sites-api-openapi.yml
  format: yaml
  label: Arena Sites API
  slug: arena-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-sites-api-openapi.yml
- filename: arena-sports-api-openapi.yml
  format: yaml
  label: Arena Sports API
  slug: arena-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-sports-api-openapi.yml
- filename: arena-stream-templates-api-openapi.yml
  format: yaml
  label: Arena Stream Templates API
  slug: arena-stream-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-stream-templates-api-openapi.yml
- filename: arena-tags-api-openapi.yml
  format: yaml
  label: Arena Tags API
  slug: arena-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-tags-api-openapi.yml
- filename: arena-users-api-openapi.yml
  format: yaml
  label: Arena Users API
  slug: arena-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: arena.im
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - postman
hosts:
- cert_expires: Feb 24 03:58:03 2027 GMT
  host: arena.im
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  6 05:04:25 2027 GMT
  host: developers.arena.im
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: api.arena.im
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arena, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Arena
provider_slug: arena
slug: arena-domain-security
source_filename: arena-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arena.im\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:58:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.arena.im\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 05:04:25 2027 GMT\n  hsts: false\n- host: api.arena.im\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: arena.im\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arena/security/arena-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Developer Tools
- Audience Engagement
- Live Chat
- Live Blog
- Comments
- Community
- Real-Time
- Moderation
- Media
---
