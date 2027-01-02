---
api_specs:
- filename: epidemic-sound-assets-api-openapi.yml
  format: yaml
  label: Epidemic Sound Assets API
  slug: epidemic-sound-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epidemic-sound/openapi/epidemic-sound-assets-api-openapi.yml
- filename: epidemic-sound-authentication-api-openapi.yml
  format: yaml
  label: Epidemic Sound Authentication API
  slug: epidemic-sound-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epidemic-sound/openapi/epidemic-sound-authentication-api-openapi.yml
- filename: epidemic-sound-beta-api-openapi.yml
  format: yaml
  label: Epidemic Sound Beta API
  slug: epidemic-sound-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epidemic-sound/openapi/epidemic-sound-beta-api-openapi.yml
- filename: epidemic-sound-browse-search-api-openapi.yml
  format: yaml
  label: Epidemic Sound Browse & search API
  slug: epidemic-sound-browse-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epidemic-sound/openapi/epidemic-sound-browse-search-api-openapi.yml
- filename: epidemic-sound-reporting-api-openapi.yml
  format: yaml
  label: Epidemic Sound Reporting API
  slug: epidemic-sound-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epidemic-sound/openapi/epidemic-sound-reporting-api-openapi.yml
- filename: epidemic-sound-safelisting-api-openapi.yml
  format: yaml
  label: Epidemic Sound Safelisting API
  slug: epidemic-sound-safelisting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epidemic-sound/openapi/epidemic-sound-safelisting-api-openapi.yml
- filename: epidemic-sound-sound-effects-api-openapi.yml
  format: yaml
  label: Epidemic Sound Effects API
  slug: epidemic-sound-sound-effects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epidemic-sound/openapi/epidemic-sound-sound-effects-api-openapi.yml
- filename: epidemic-sound-tracks-api-openapi.yml
  format: yaml
  label: Epidemic Sound Tracks API
  slug: epidemic-sound-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epidemic-sound/openapi/epidemic-sound-tracks-api-openapi.yml
- filename: epidemic-sound-users-api-openapi.yml
  format: yaml
  label: Epidemic Sound Users API
  slug: epidemic-sound-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epidemic-sound/openapi/epidemic-sound-users-api-openapi.yml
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
  domain: epidemicsound.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 23 16:53:12 2027 GMT
  host: www.epidemicsound.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 20:21:09 2027 GMT
  host: developers.epidemicsound.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 20:21:09 2027 GMT
  host: partner-content-api.epidemicsound.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Epidemic Sound Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Epidemic Sound, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Epidemic Sound
provider_slug: epidemic-sound
slug: epidemic-sound-domain-security
source_filename: epidemic-sound-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.epidemicsound.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 16:53:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.epidemicsound.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:21:09 2027 GMT\n  hsts: false\n- host: partner-content-api.epidemicsound.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:21:09 2027 GMT\n  hsts: null\ndomains:\n- domain: epidemicsound.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/epidemic-sound/security/epidemic-sound-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Sound Effects
- Royalty-Free Music
- Audio
- Audio Licensing
- Soundtracking
- Sync Licensing
- Creators
- Video
- AI Voiceover
- Semantic Search
- MCP
---
