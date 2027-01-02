---
api_specs:
- filename: daily-co-domain-api-openapi.yml
  format: yaml
  label: Daily Domain API
  slug: daily-co-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-domain-api-openapi.yml
- filename: daily-co-meetings-api-openapi.yml
  format: yaml
  label: Daily Meetings API
  slug: daily-co-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-meetings-api-openapi.yml
- filename: daily-co-presence-api-openapi.yml
  format: yaml
  label: Daily Presence API
  slug: daily-co-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-presence-api-openapi.yml
- filename: daily-co-recordings-api-openapi.yml
  format: yaml
  label: Daily Recordings API
  slug: daily-co-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-recordings-api-openapi.yml
- filename: daily-co-rooms-api-openapi.yml
  format: yaml
  label: Daily Rooms API
  slug: daily-co-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-rooms-api-openapi.yml
- filename: daily-co-webhooks-api-openapi.yml
  format: yaml
  label: Daily Webhooks API
  slug: daily-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-webhooks-api-openapi.yml
- filename: daily-co-meeting-tokens-api-openapi.yml
  format: yaml
  label: Daily Meeting Tokens API
  slug: daily-co-meeting-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-meeting-tokens-api-openapi.yml
- filename: daily-co-phone-numbers-api-openapi.yml
  format: yaml
  label: Daily Phone Numbers API
  slug: daily-co-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-phone-numbers-api-openapi.yml
- filename: daily-co-batch-rooms-api-openapi.yml
  format: yaml
  label: Daily Batch/rooms API
  slug: daily-co-batch-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-batch-rooms-api-openapi.yml
- filename: daily-co-domain-dialin-config-api-openapi.yml
  format: yaml
  label: Daily Domain Dialin Config API
  slug: daily-co-domain-dialin-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-domain-dialin-config-api-openapi.yml
- filename: daily-co-logs-api-openapi.yml
  format: yaml
  label: Daily Logs API
  slug: daily-co-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-logs-api-openapi.yml
- filename: daily-co-transcript-api-openapi.yml
  format: yaml
  label: Daily Transcript API
  slug: daily-co-transcript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-transcript-api-openapi.yml
- filename: daily-co-dial-in-api-openapi.yml
  format: yaml
  label: Daily Dial In API
  slug: daily-co-dial-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-co/openapi/daily-co-dial-in-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:help@daily.co"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: daily.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 23 11:56:43 2027 GMT
  host: www.daily.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: docs.pipecat.daily.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 01:53:05 2027 GMT
  host: api.pipecat.daily.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Daily Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Daily, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Daily
provider_slug: daily-co
slug: daily-co-domain-security
source_filename: daily-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.daily.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 11:56:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pipecat.daily.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pipecat.daily.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 01:53:05 2027 GMT\n  hsts: null\ndomains:\n- domain: daily.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:help@daily.co\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/daily-co/security/daily-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Daily
- Real-Time
- WebRTC
- Video
- Audio
- SDK
- Voice AI
- Recording
- Transcription
- Voice
---
