---
api_specs:
- filename: aircaps-ai-account-api-openapi.yml
  format: yaml
  label: AirCaps AI Account API
  slug: aircaps-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-account-api-openapi.yml
- filename: aircaps-ai-diarizations-api-openapi.yml
  format: yaml
  label: AirCaps AI Diarizations API
  slug: aircaps-ai-diarizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-diarizations-api-openapi.yml
- filename: aircaps-ai-files-api-openapi.yml
  format: yaml
  label: AirCaps AI Files API
  slug: aircaps-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-files-api-openapi.yml
- filename: aircaps-ai-realtime-api-openapi.yml
  format: yaml
  label: AirCaps AI Realtime API
  slug: aircaps-ai-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-realtime-api-openapi.yml
- filename: aircaps-ai-speakers-api-openapi.yml
  format: yaml
  label: AirCaps AI Speakers API
  slug: aircaps-ai-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-speakers-api-openapi.yml
- filename: aircaps-ai-transcripts-api-openapi.yml
  format: yaml
  label: AirCaps AI Transcripts API
  slug: aircaps-ai-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-transcripts-api-openapi.yml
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
  domain: aircaps.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aircaps.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  2 03:35:35 2027 GMT
  host: aircaps.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 04:27:48 2027 GMT
  host: api.aircaps.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AirCaps AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AirCaps AI, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AirCaps AI
provider_slug: aircaps-ai
slug: aircaps-ai-domain-security
source_filename: aircaps-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aircaps.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:35:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.aircaps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 04:27:48 2027 GMT\n  hsts: null\ndomains:\n- domain: aircaps.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aircaps.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aircaps-ai/security/aircaps-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Voice AI
- Speech-to-Text
- Diarization
- Speaker Identification
---
