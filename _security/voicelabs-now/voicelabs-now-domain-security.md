---
api_specs:
- filename: voicelabs-now-openapi-generated.yml
  format: yaml
  label: VoiceLabs API
  slug: voicelabs-now-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/_ae-authored/voicelabs-now-openapi-generated.yml
- filename: voicelabs-now-generation-api-openapi.yml
  format: yaml
  label: VoiceLabs Generation API
  slug: voicelabs-now-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-generation-api-openapi.yml
- filename: voicelabs-now-voice-cloning-api-openapi.yml
  format: yaml
  label: VoiceLabs Voice cloning API
  slug: voicelabs-now-voice-cloning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-voice-cloning-api-openapi.yml
- filename: voicelabs-now-voices-history-api-openapi.yml
  format: yaml
  label: VoiceLabs Voices & history API
  slug: voicelabs-now-voices-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-voices-history-api-openapi.yml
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
  domain: voicelabs.now
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  4 10:00:10 2027 GMT
  host: voicelabs.now
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  4 10:00:10 2027 GMT
  host: app.voicelabs.now
  hsts: true
  hsts_max_age: 63072000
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
name: VoiceLabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VoiceLabs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: VoiceLabs
provider_slug: voicelabs-now
slug: voicelabs-now-domain-security
source_filename: voicelabs-now-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voicelabs.now\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:00:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.voicelabs.now\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:00:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: voicelabs.now\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voicelabs-now/security/voicelabs-now-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Text-to-Speech
- Voice Cloning
- AI Studio
- Browser-Based
- Cloud GPU
- Synthetic Audio
---
