---
api_specs:
- filename: devialet-audio-settings-api-openapi.yml
  format: yaml
  label: Devialet Audio Settings API
  slug: devialet-audio-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devialet/openapi/devialet-audio-settings-api-openapi.yml
- filename: devialet-devices-api-openapi.yml
  format: yaml
  label: Devialet Devices API
  slug: devialet-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devialet/openapi/devialet-devices-api-openapi.yml
- filename: devialet-groups-api-openapi.yml
  format: yaml
  label: Devialet Groups API
  slug: devialet-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devialet/openapi/devialet-groups-api-openapi.yml
- filename: devialet-playback-api-openapi.yml
  format: yaml
  label: Devialet Playback API
  slug: devialet-playback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devialet/openapi/devialet-playback-api-openapi.yml
- filename: devialet-sound-control-api-openapi.yml
  format: yaml
  label: Devialet Sound Control API
  slug: devialet-sound-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devialet/openapi/devialet-sound-control-api-openapi.yml
- filename: devialet-systems-api-openapi.yml
  format: yaml
  label: Devialet Systems API
  slug: devialet-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devialet/openapi/devialet-systems-api-openapi.yml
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
  dnssec_validated: false
  domain: devialet.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 28 12:33:07 2027 GMT
  host: www.devialet.com
  hsts: null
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
- cert_expires: Mar  8 23:39:37 2027 GMT
  host: help.devialet.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 192.168.1.20
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Devialet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Devialet, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Devialet
provider_slug: devialet
slug: devialet-domain-security
source_filename: devialet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.devialet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:33:07 2027 GMT\n  hsts: null\n- host: help.devialet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:39:37 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: 192.168.1.20\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: devialet.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/devialet/security/devialet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Audio
- Consumer Electronics
- Smart Speakers
- Home Automation
- Custom Installation
- Device Control
- Local Network API
- IoT
- Hardware
- Music
- France
---
