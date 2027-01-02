---
api_specs:
- filename: audiostack-content-api-openapi.yml
  format: yaml
  label: AudioStack Content API
  slug: audiostack-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-content-api-openapi.yml
- filename: audiostack-creator-api-openapi.yml
  format: yaml
  label: AudioStack Creator API
  slug: audiostack-creator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-creator-api-openapi.yml
- filename: audiostack-analytics-api-openapi.yml
  format: yaml
  label: AudioStack Analytics API
  slug: audiostack-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-analytics-api-openapi.yml
- filename: audiostack-assets-sound-effects-api-openapi.yml
  format: yaml
  label: AudioStack Assets - Sound Effects API
  slug: audiostack-assets-sound-effects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-assets-sound-effects-api-openapi.yml
- filename: audiostack-assets-sound-templates-api-openapi.yml
  format: yaml
  label: AudioStack Assets - Sound Templates API
  slug: audiostack-assets-sound-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-assets-sound-templates-api-openapi.yml
- filename: audiostack-assets-voices-api-openapi.yml
  format: yaml
  label: AudioStack Assets - Voices API
  slug: audiostack-assets-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-assets-voices-api-openapi.yml
- filename: audiostack-audioform-api-openapi.yml
  format: yaml
  label: AudioStack Audioform API
  slug: audiostack-audioform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-audioform-api-openapi.yml
- filename: audiostack-brief-api-openapi.yml
  format: yaml
  label: AudioStack Brief API
  slug: audiostack-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-brief-api-openapi.yml
- filename: audiostack-health-api-openapi.yml
  format: yaml
  label: AudioStack Health API
  slug: audiostack-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-health-api-openapi.yml
- filename: audiostack-story-api-openapi.yml
  format: yaml
  label: AudioStack Story API
  slug: audiostack-story-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiostack/openapi/audiostack-story-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: audiostack.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: api.audio
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 13:04:00 2027 GMT
  host: audiostack.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 16:42:06 2027 GMT
  host: docs.audiostack.ai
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
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: v2.api.audio
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AudioStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AudioStack, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AudioStack
provider_slug: audiostack
slug: audiostack-domain-security
source_filename: audiostack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audiostack.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 13:04:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.audiostack.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:42:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: v2.api.audio\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: audiostack.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: api.audio\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audiostack/security/audiostack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Audio
- Advertising
- Platform
---
