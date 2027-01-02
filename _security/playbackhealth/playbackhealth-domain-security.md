---
api_specs:
- filename: playbackhealth-authorize-api-openapi.yml
  format: yaml
  label: Playback Health Authorize API
  slug: playbackhealth-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playbackhealth/openapi/playbackhealth-authorize-api-openapi.yml
- filename: playbackhealth-notes-api-openapi.yml
  format: yaml
  label: Playback Health Notes API
  slug: playbackhealth-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playbackhealth/openapi/playbackhealth-notes-api-openapi.yml
- filename: playbackhealth-transcriptions-api-openapi.yml
  format: yaml
  label: Playback Health Transcriptions API
  slug: playbackhealth-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playbackhealth/openapi/playbackhealth-transcriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: playbackhealth.com
  mta_sts: false
  mx: 10
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 17:46:28 2027 GMT
  host: playbackhealth.com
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
name: Playback Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Playback Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Playback Health
provider_slug: playbackhealth
slug: playbackhealth-domain-security
source_filename: playbackhealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playbackhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:46:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: playbackhealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 10\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playbackhealth/security/playbackhealth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Clinical Documentation
- Ambient AI
- Transcription
- Patient Engagement
---
