---
api_specs:
- filename: narakeet-account-api-openapi.yml
  format: yaml
  label: Narakeet Account API
  slug: narakeet-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narakeet/openapi/narakeet-account-api-openapi.yml
- filename: narakeet-text-to-speech-api-openapi.yml
  format: yaml
  label: Narakeet Text to Speech API
  slug: narakeet-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narakeet/openapi/narakeet-text-to-speech-api-openapi.yml
- filename: narakeet-video-api-openapi.yml
  format: yaml
  label: Narakeet Video API
  slug: narakeet-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narakeet/openapi/narakeet-video-api-openapi.yml
- filename: narakeet-voices-api-openapi.yml
  format: yaml
  label: Narakeet Voices API
  slug: narakeet-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narakeet/openapi/narakeet-voices-api-openapi.yml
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
  domain: narakeet.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 29 08:29:27 2027 GMT
  host: www.narakeet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 08:29:27 2027 GMT
  host: api.narakeet.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Narakeet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Narakeet, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Narakeet
provider_slug: narakeet
slug: narakeet-domain-security
source_filename: narakeet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.narakeet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 08:29:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.narakeet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 08:29:27 2027 GMT\n  hsts: null\ndomains:\n- domain: narakeet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/narakeet/security/narakeet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Text-to-Speech
- Voice
- Audio
- Video
- Artificial Intelligence
- Media Generation
---
