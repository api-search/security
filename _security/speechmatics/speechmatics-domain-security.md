---
api_specs:
- filename: speechmatics-api-keys-api-openapi.yml
  format: yaml
  label: Speechmatics API Keys API
  slug: speechmatics-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speechmatics/openapi/speechmatics-api-keys-api-openapi.yml
- filename: speechmatics-jobs-api-openapi.yml
  format: yaml
  label: Speechmatics Jobs API
  slug: speechmatics-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speechmatics/openapi/speechmatics-jobs-api-openapi.yml
- filename: speechmatics-projects-api-openapi.yml
  format: yaml
  label: Speechmatics Projects API
  slug: speechmatics-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speechmatics/openapi/speechmatics-projects-api-openapi.yml
- filename: speechmatics-usage-api-openapi.yml
  format: yaml
  label: Speechmatics Usage API
  slug: speechmatics-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speechmatics/openapi/speechmatics-usage-api-openapi.yml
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
  domain: speechmatics.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 17 00:52:49 2027 GMT
  host: www.speechmatics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 09:36:27 2027 GMT
  host: portal.speechmatics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 04:15:28 2027 GMT
  host: docs.speechmatics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Speechmatics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Speechmatics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Speechmatics
provider_slug: speechmatics
slug: speechmatics-domain-security
source_filename: speechmatics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.speechmatics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 00:52:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: portal.speechmatics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:36:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.speechmatics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:15:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: speechmatics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speechmatics/security/speechmatics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Speech Recognition
- Speech-to-Text
- Transcription
- Real-Time Transcription
- Batch Transcription
- Speaker Diarization
- Text-to-Speech
- Voice AI
- Natural Language Processing
- Audio Processing
- WebSocket
- REST
- Voice
---
