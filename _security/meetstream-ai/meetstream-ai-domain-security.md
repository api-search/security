---
api_specs:
- filename: meetstream-ai-bots-api-openapi.yml
  format: yaml
  label: MeetStream.ai Bots API
  slug: meetstream-ai-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetstream-ai/openapi/meetstream-ai-bots-api-openapi.yml
- filename: meetstream-ai-calendar-api-openapi.yml
  format: yaml
  label: MeetStream.ai Calendar API
  slug: meetstream-ai-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetstream-ai/openapi/meetstream-ai-calendar-api-openapi.yml
- filename: meetstream-ai-googlelogin-api-openapi.yml
  format: yaml
  label: MeetStream.ai Google Login API
  slug: meetstream-ai-googlelogin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetstream-ai/openapi/meetstream-ai-googlelogin-api-openapi.yml
- filename: meetstream-ai-mia-api-openapi.yml
  format: yaml
  label: MeetStream.ai Mia API
  slug: meetstream-ai-mia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetstream-ai/openapi/meetstream-ai-mia-api-openapi.yml
- filename: meetstream-ai-teamslogin-api-openapi.yml
  format: yaml
  label: MeetStream.ai Teams Login API
  slug: meetstream-ai-teamslogin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetstream-ai/openapi/meetstream-ai-teamslogin-api-openapi.yml
- filename: meetstream-ai-transcription-api-openapi.yml
  format: yaml
  label: MeetStream.ai Transcription API
  slug: meetstream-ai-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetstream-ai/openapi/meetstream-ai-transcription-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: meetstream.ai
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
  - zoom
hosts:
- cert_expires: Feb  6 02:48:45 2027 GMT
  host: meetstream.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 14:33:21 2027 GMT
  host: docs.meetstream.ai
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
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: api.meetstream.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MeetStream.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MeetStream.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MeetStream.ai
provider_slug: meetstream-ai
slug: meetstream-ai-domain-security
source_filename: meetstream-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meetstream.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:48:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.meetstream.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:33:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.meetstream.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: meetstream.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meetstream-ai/security/meetstream-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Meetings
- Video
- Audio
- Automation
---
