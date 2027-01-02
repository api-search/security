---
api_specs:
- filename: lurkapi-account-api-openapi.yml
  format: yaml
  label: LurkAPI Account API
  slug: lurkapi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-account-api-openapi.yml
- filename: lurkapi-bluesky-api-openapi.yml
  format: yaml
  label: LurkAPI Bluesky API
  slug: lurkapi-bluesky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-bluesky-api-openapi.yml
- filename: lurkapi-ebay-api-openapi.yml
  format: yaml
  label: LurkAPI eBay API
  slug: lurkapi-ebay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-ebay-api-openapi.yml
- filename: lurkapi-facebook-api-openapi.yml
  format: yaml
  label: LurkAPI Facebook API
  slug: lurkapi-facebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-facebook-api-openapi.yml
- filename: lurkapi-google-api-openapi.yml
  format: yaml
  label: LurkAPI Google API
  slug: lurkapi-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-google-api-openapi.yml
- filename: lurkapi-instagram-api-openapi.yml
  format: yaml
  label: LurkAPI Instagram API
  slug: lurkapi-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-instagram-api-openapi.yml
- filename: lurkapi-link-in-bio-api-openapi.yml
  format: yaml
  label: LurkAPI Link In Bio API
  slug: lurkapi-link-in-bio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-link-in-bio-api-openapi.yml
- filename: lurkapi-reddit-api-openapi.yml
  format: yaml
  label: LurkAPI Reddit API
  slug: lurkapi-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-reddit-api-openapi.yml
- filename: lurkapi-snapchat-api-openapi.yml
  format: yaml
  label: LurkAPI Snapchat API
  slug: lurkapi-snapchat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-snapchat-api-openapi.yml
- filename: lurkapi-telegram-api-openapi.yml
  format: yaml
  label: LurkAPI Telegram API
  slug: lurkapi-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-telegram-api-openapi.yml
- filename: lurkapi-threads-api-openapi.yml
  format: yaml
  label: LurkAPI Threads API
  slug: lurkapi-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-threads-api-openapi.yml
- filename: lurkapi-tiktok-api-openapi.yml
  format: yaml
  label: LurkAPI Tik Tok API
  slug: lurkapi-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-tiktok-api-openapi.yml
- filename: lurkapi-web-api-openapi.yml
  format: yaml
  label: LurkAPI Web API
  slug: lurkapi-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-web-api-openapi.yml
- filename: lurkapi-x-twitter-api-openapi.yml
  format: yaml
  label: LurkAPI X (Twitter) API
  slug: lurkapi-x-twitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-x-twitter-api-openapi.yml
- filename: lurkapi-youtube-api-openapi.yml
  format: yaml
  label: LurkAPI YouTube API
  slug: lurkapi-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-youtube-api-openapi.yml
- filename: lurkapi-linked-in-api-openapi.yml
  format: yaml
  label: LurkAPI Linked In API
  slug: lurkapi-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-linked-in-api-openapi.yml
- filename: lurkapi-truthsocial-api-openapi.yml
  format: yaml
  label: LurkAPI Truthsocial API
  slug: lurkapi-truthsocial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lurkapi/openapi/lurkapi-truthsocial-api-openapi.yml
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
  domain: lurkapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 15:31:30 2027 GMT
  host: lurkapi.com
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
- cert_expires: Feb 26 15:31:30 2027 GMT
  host: api.lurkapi.com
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
name: LurkAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LurkAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LurkAPI
provider_slug: lurkapi
slug: lurkapi-domain-security
source_filename: lurkapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lurkapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 15:31:30 2027 GMT\n  hsts: false\n- host: api.lurkapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 15:31:30 2027 GMT\n  hsts: false\ndomains:\n- domain: lurkapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lurkapi/security/lurkapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Social Media
- Data API
- AI Integration
- Advertising
- Analytics
---
