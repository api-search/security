---
api_specs:
- filename: discord-interactions-api-openapi.yml
  format: yaml
  label: Discord Interactions API
  slug: discord-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-interactions-api-openapi.yml
- filename: discord-webhook-events-api-openapi.yml
  format: yaml
  label: Discord Webhook Events API
  slug: discord-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-webhook-events-api-openapi.yml
- filename: discord-applications-api-openapi.yml
  format: yaml
  label: Discord Applications API
  slug: discord-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-applications-api-openapi.yml
- filename: discord-channels-api-openapi.yml
  format: yaml
  label: Discord Channels API
  slug: discord-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-channels-api-openapi.yml
- filename: discord-gateway-api-openapi.yml
  format: yaml
  label: Discord Gateway API
  slug: discord-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-gateway-api-openapi.yml
- filename: discord-guilds-api-openapi.yml
  format: yaml
  label: Discord Guilds API
  slug: discord-guilds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-guilds-api-openapi.yml
- filename: discord-invites-api-openapi.yml
  format: yaml
  label: Discord Invites API
  slug: discord-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-invites-api-openapi.yml
- filename: discord-stage-instances-api-openapi.yml
  format: yaml
  label: Discord Stage Instances API
  slug: discord-stage-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-stage-instances-api-openapi.yml
- filename: discord-sticker-packs-api-openapi.yml
  format: yaml
  label: Discord Sticker Packs API
  slug: discord-sticker-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-sticker-packs-api-openapi.yml
- filename: discord-stickers-api-openapi.yml
  format: yaml
  label: Discord Stickers API
  slug: discord-stickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-stickers-api-openapi.yml
- filename: discord-users-api-openapi.yml
  format: yaml
  label: Discord Users API
  slug: discord-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-users-api-openapi.yml
- filename: discord-voice-api-openapi.yml
  format: yaml
  label: Discord Voice API
  slug: discord-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-voice-api-openapi.yml
- filename: discord-webhooks-api-openapi.yml
  format: yaml
  label: Discord Webhooks API
  slug: discord-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-webhooks-api-openapi.yml
- filename: discord-oauth2-api-openapi.yml
  format: yaml
  label: Discord Oauth2 API
  slug: discord-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-oauth2-api-openapi.yml
- filename: discord-lobbies-api-openapi.yml
  format: yaml
  label: Discord Lobbies API
  slug: discord-lobbies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-lobbies-api-openapi.yml
- filename: discord-partner-sdk-api-openapi.yml
  format: yaml
  label: Discord Partner Sdk API
  slug: discord-partner-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-partner-sdk-api-openapi.yml
- filename: discord-skus-api-openapi.yml
  format: yaml
  label: Discord Skus API
  slug: discord-skus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-skus-api-openapi.yml
- filename: discord-soundboard-default-sounds-api-openapi.yml
  format: yaml
  label: Discord Soundboard Default Sounds API
  slug: discord-soundboard-default-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-soundboard-default-sounds-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: discord.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - slack
hosts:
- cert_expires: Jan 25 06:42:35 2027 GMT
  host: www.discord.com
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
- cert_expires: Jan 25 06:42:35 2027 GMT
  host: discord.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Discord Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Discord, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Discord
provider_slug: discord
slug: discord-domain-security
source_filename: discord-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.discord.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:42:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: discord.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:42:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: discord.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n  \
  \  published: false\n"
source_yaml_url: https://artifacts.apis.io/discord/security/discord-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Discord
- Chat
- Communications
- Gaming
- Messaging
- Social
- Video
- Voice
- Real-Time
---
