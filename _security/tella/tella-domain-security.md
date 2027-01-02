---
api_specs:
- filename: tella-account-api-openapi.yml
  format: yaml
  label: Tella Account API
  slug: tella-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-account-api-openapi.yml
- filename: tella-agent-chats-api-openapi.yml
  format: yaml
  label: Tella Agent chats API
  slug: tella-agent-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-agent-chats-api-openapi.yml
- filename: tella-analytics-api-openapi.yml
  format: yaml
  label: Tella Analytics API
  slug: tella-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-analytics-api-openapi.yml
- filename: tella-auto-capture-api-openapi.yml
  format: yaml
  label: Tella Auto Capture API
  slug: tella-auto-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-auto-capture-api-openapi.yml
- filename: tella-backgrounds-api-openapi.yml
  format: yaml
  label: Tella Backgrounds API
  slug: tella-backgrounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-backgrounds-api-openapi.yml
- filename: tella-clips-api-openapi.yml
  format: yaml
  label: Tella Clips API
  slug: tella-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-clips-api-openapi.yml
- filename: tella-credit-usage-api-openapi.yml
  format: yaml
  label: Tella Credit usage API
  slug: tella-credit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-credit-usage-api-openapi.yml
- filename: tella-invoices-api-openapi.yml
  format: yaml
  label: Tella Invoices API
  slug: tella-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-invoices-api-openapi.yml
- filename: tella-library-api-openapi.yml
  format: yaml
  label: Tella Library API
  slug: tella-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-library-api-openapi.yml
- filename: tella-playlist-groups-api-openapi.yml
  format: yaml
  label: Tella Playlist Groups API
  slug: tella-playlist-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-playlist-groups-api-openapi.yml
- filename: tella-playlists-api-openapi.yml
  format: yaml
  label: Tella Playlists API
  slug: tella-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-playlists-api-openapi.yml
- filename: tella-sources-api-openapi.yml
  format: yaml
  label: Tella Sources API
  slug: tella-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-sources-api-openapi.yml
- filename: tella-tags-api-openapi.yml
  format: yaml
  label: Tella Tags API
  slug: tella-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-tags-api-openapi.yml
- filename: tella-tella-motion-api-openapi.yml
  format: yaml
  label: Tella Tella Motion API
  slug: tella-tella-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-tella-motion-api-openapi.yml
- filename: tella-transcription-settings-api-openapi.yml
  format: yaml
  label: Tella Transcription settings API
  slug: tella-transcription-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-transcription-settings-api-openapi.yml
- filename: tella-videos-api-openapi.yml
  format: yaml
  label: Tella Videos API
  slug: tella-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-videos-api-openapi.yml
- filename: tella-voiceovers-api-openapi.yml
  format: yaml
  label: Tella Voiceovers API
  slug: tella-voiceovers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-voiceovers-api-openapi.yml
- filename: tella-webhooks-api-openapi.yml
  format: yaml
  label: Tella Webhooks API
  slug: tella-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-webhooks-api-openapi.yml
- filename: tella-workspace-members-api-openapi.yml
  format: yaml
  label: Tella Workspace members API
  slug: tella-workspace-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-workspace-members-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tella.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Mar 23 10:20:16 2027 GMT
  host: tella.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tella Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tella, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tella
provider_slug: tella
slug: tella-domain-security
source_filename: tella-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tella.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 10:20:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tella.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tella/security/tella-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Video
- Video Editing
- Screen Recording
- Artificial Intelligence
- MCP
- Webhook
- Content Creation
---
