---
api_specs:
- filename: bitmovin-config-api-openapi.yml
  format: yaml
  label: Bitmovin Config API
  slug: bitmovin-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-config-api-openapi.yml
- filename: bitmovin-configurations-api-openapi.yml
  format: yaml
  label: Bitmovin Configurations API
  slug: bitmovin-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-configurations-api-openapi.yml
- filename: bitmovin-emails-api-openapi.yml
  format: yaml
  label: Bitmovin Emails API
  slug: bitmovin-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-emails-api-openapi.yml
- filename: bitmovin-encodings-api-openapi.yml
  format: yaml
  label: Bitmovin Encodings API
  slug: bitmovin-encodings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-encodings-api-openapi.yml
- filename: bitmovin-filters-api-openapi.yml
  format: yaml
  label: Bitmovin Filters API
  slug: bitmovin-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-filters-api-openapi.yml
- filename: bitmovin-infrastructure-api-openapi.yml
  format: yaml
  label: Bitmovin Infrastructure API
  slug: bitmovin-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-infrastructure-api-openapi.yml
- filename: bitmovin-inputs-api-openapi.yml
  format: yaml
  label: Bitmovin Inputs API
  slug: bitmovin-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-inputs-api-openapi.yml
- filename: bitmovin-live-api-openapi.yml
  format: yaml
  label: Bitmovin Live API
  slug: bitmovin-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-live-api-openapi.yml
- filename: bitmovin-manifests-api-openapi.yml
  format: yaml
  label: Bitmovin Manifests API
  slug: bitmovin-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-manifests-api-openapi.yml
- filename: bitmovin-notifications-api-openapi.yml
  format: yaml
  label: Bitmovin Notifications API
  slug: bitmovin-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-notifications-api-openapi.yml
- filename: bitmovin-outputs-api-openapi.yml
  format: yaml
  label: Bitmovin Outputs API
  slug: bitmovin-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-outputs-api-openapi.yml
- filename: bitmovin-search-api-openapi.yml
  format: yaml
  label: Bitmovin Search API
  slug: bitmovin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-search-api-openapi.yml
- filename: bitmovin-signing-keys-api-openapi.yml
  format: yaml
  label: Bitmovin Signing-keys API
  slug: bitmovin-signing-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-signing-keys-api-openapi.yml
- filename: bitmovin-templates-api-openapi.yml
  format: yaml
  label: Bitmovin Templates API
  slug: bitmovin-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-templates-api-openapi.yml
- filename: bitmovin-video-api-openapi.yml
  format: yaml
  label: Bitmovin Video API
  slug: bitmovin-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-video-api-openapi.yml
- filename: bitmovin-webhooks-api-openapi.yml
  format: yaml
  label: Bitmovin Webhooks API
  slug: bitmovin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitmovin/openapi/bitmovin-webhooks-api-openapi.yml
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
  domain: bitmovin.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar  2 10:01:06 2027 GMT
  host: bitmovin.com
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
- cert_expires: Jan 30 13:51:00 2027 GMT
  host: developer.bitmovin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 09:28:34 2027 GMT
  host: api.bitmovin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bitmovin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bitmovin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bitmovin
provider_slug: bitmovin
slug: bitmovin-domain-security
source_filename: bitmovin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitmovin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:01:06 2027 GMT\n  hsts: null\n- host: developer.bitmovin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 13:51:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bitmovin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 09:28:34 2027 GMT\n  hsts: null\ndomains:\n- domain: bitmovin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitmovin/security/bitmovin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Encoding
- Streaming
- Live Streaming
- VOD
- Adaptive Bitrate
- HLS
- DASH
- DRM
- Player
- Analytics
- Media
- Cloud
---
