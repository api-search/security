---
api_specs:
- filename: wellsaid-clips-api-openapi.yml
  format: yaml
  label: WellSaid Labs Clips API
  slug: wellsaid-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-clips-api-openapi.yml
- filename: wellsaid-pronunciation-api-openapi.yml
  format: yaml
  label: WellSaid Labs Pronunciation API
  slug: wellsaid-pronunciation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-pronunciation-api-openapi.yml
- filename: wellsaid-text-to-speech-api-openapi.yml
  format: yaml
  label: WellSaid Labs Text-to-Speech API
  slug: wellsaid-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-text-to-speech-api-openapi.yml
- filename: wellsaid-voices-api-openapi.yml
  format: yaml
  label: WellSaid Labs Voices API
  slug: wellsaid-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-voices-api-openapi.yml
- filename: wellsaid-voice-avatars-api-openapi.yml
  format: yaml
  label: WellSaid Labs Voice Avatars API
  slug: wellsaid-voice-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-voice-avatars-api-openapi.yml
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
  domain: wellsaidlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 16:25:37 2027 GMT
  host: wellsaidlabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 11:01:36 2027 GMT
  host: docs.wellsaidlabs.com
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
- cert_expires: Mar  9 14:19:34 2027 GMT
  host: api.wellsaidlabs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WellSaid Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WellSaid Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WellSaid Labs
provider_slug: wellsaid
slug: wellsaid-domain-security
source_filename: wellsaid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wellsaidlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:25:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.wellsaidlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 11:01:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wellsaidlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:19:34 2027 GMT\n  hsts: null\ndomains:\n- domain: wellsaidlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wellsaid/security/wellsaid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Text-to-Speech
- Voice
- Audio
---
