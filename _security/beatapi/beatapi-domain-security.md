---
api_specs:
- filename: beatapi-account-api-openapi.yml
  format: yaml
  label: BeatAPI Account API
  slug: beatapi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-account-api-openapi.yml
- filename: beatapi-capabilities-api-openapi.yml
  format: yaml
  label: BeatAPI Capabilities API
  slug: beatapi-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-capabilities-api-openapi.yml
- filename: beatapi-decisions-api-openapi.yml
  format: yaml
  label: BeatAPI Decisions API
  slug: beatapi-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-decisions-api-openapi.yml
- filename: beatapi-ecommerce-video-api-openapi.yml
  format: yaml
  label: BeatAPI Ecommerce Video API
  slug: beatapi-ecommerce-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-ecommerce-video-api-openapi.yml
- filename: beatapi-effects-api-openapi.yml
  format: yaml
  label: BeatAPI Effects API
  slug: beatapi-effects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-effects-api-openapi.yml
- filename: beatapi-files-api-openapi.yml
  format: yaml
  label: BeatAPI Files API
  slug: beatapi-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-files-api-openapi.yml
- filename: beatapi-generation-api-openapi.yml
  format: yaml
  label: BeatAPI Generation API
  slug: beatapi-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-generation-api-openapi.yml
- filename: beatapi-music-video-api-openapi.yml
  format: yaml
  label: BeatAPI Music Video API
  slug: beatapi-music-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-music-video-api-openapi.yml
- filename: beatapi-realtime-video-api-openapi.yml
  format: yaml
  label: BeatAPI Realtime Video API
  slug: beatapi-realtime-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-realtime-video-api-openapi.yml
- filename: beatapi-social-data-api-openapi.yml
  format: yaml
  label: BeatAPI Social Data API
  slug: beatapi-social-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-social-data-api-openapi.yml
- filename: beatapi-tasks-api-openapi.yml
  format: yaml
  label: BeatAPI Tasks API
  slug: beatapi-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-tasks-api-openapi.yml
- filename: beatapi-text-api-openapi.yml
  format: yaml
  label: BeatAPI Text API
  slug: beatapi-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-text-api-openapi.yml
- filename: beatapi-usage-api-openapi.yml
  format: yaml
  label: BeatAPI Usage API
  slug: beatapi-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-usage-api-openapi.yml
- filename: beatapi-video-analysis-api-openapi.yml
  format: yaml
  label: BeatAPI Video Analysis API
  slug: beatapi-video-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-video-analysis-api-openapi.yml
- filename: beatapi-web-search-api-openapi.yml
  format: yaml
  label: BeatAPI Web Search API
  slug: beatapi-web-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-web-search-api-openapi.yml
- filename: beatapi-webhooks-api-openapi.yml
  format: yaml
  label: BeatAPI Webhooks API
  slug: beatapi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-webhooks-api-openapi.yml
- filename: beatapi-workflows-api-openapi.yml
  format: yaml
  label: BeatAPI Workflows API
  slug: beatapi-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatapi/openapi/beatapi-workflows-api-openapi.yml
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
  domain: beatapi.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 11:44:07 2027 GMT
  host: beatapi.io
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
- cert_expires: Feb 16 06:21:50 2027 GMT
  host: docs.beatapi.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 19 11:05:34 2027 GMT
  host: api.beatapi.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BeatAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BeatAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BeatAPI
provider_slug: beatapi
slug: beatapi-domain-security
source_filename: beatapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beatapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 11:44:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.beatapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 06:21:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.beatapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 11:05:34 2027 GMT\n  hsts: null\ndomains:\n- domain: beatapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beatapi/security/beatapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Platform
- Unified API
- Data Integration
---
