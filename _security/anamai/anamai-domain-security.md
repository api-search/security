---
api_specs:
- filename: anamai-avatars-api-openapi.yml
  format: yaml
  label: Anam.ai Avatars API
  slug: anamai-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-avatars-api-openapi.yml
- filename: anamai-engine-api-openapi.yml
  format: yaml
  label: Anam.ai Engine API
  slug: anamai-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-engine-api-openapi.yml
- filename: anamai-knowledge-api-openapi.yml
  format: yaml
  label: Anam.ai Knowledge API
  slug: anamai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-knowledge-api-openapi.yml
- filename: anamai-meetings-api-openapi.yml
  format: yaml
  label: Anam.ai Meetings API
  slug: anamai-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-meetings-api-openapi.yml
- filename: anamai-personas-api-openapi.yml
  format: yaml
  label: Anam.ai Personas API
  slug: anamai-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-personas-api-openapi.yml
- filename: anamai-sessions-api-openapi.yml
  format: yaml
  label: Anam.ai Sessions API
  slug: anamai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-sessions-api-openapi.yml
- filename: anamai-share-links-api-openapi.yml
  format: yaml
  label: Anam.ai Share Links API
  slug: anamai-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-share-links-api-openapi.yml
- filename: anamai-tools-api-openapi.yml
  format: yaml
  label: Anam.ai Tools API
  slug: anamai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-tools-api-openapi.yml
- filename: anamai-voices-api-openapi.yml
  format: yaml
  label: Anam.ai Voices API
  slug: anamai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-voices-api-openapi.yml
- filename: anamai-llms-api-openapi.yml
  format: yaml
  label: Anam.ai LL Ms API
  slug: anamai-llms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-llms-api-openapi.yml
- filename: anamai-avatar-videos-api-openapi.yml
  format: yaml
  label: Anam.ai Avatar Videos API
  slug: anamai-avatar-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-avatar-videos-api-openapi.yml
- filename: anamai-pronunciation-dictionaries-api-openapi.yml
  format: yaml
  label: Anam.ai Pronunciation Dictionaries API
  slug: anamai-pronunciation-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-pronunciation-dictionaries-api-openapi.yml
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
  domain: anam.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - openai
hosts:
- cert_expires: Jan 19 18:31:00 2027 GMT
  host: anam.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 08:11:19 2027 GMT
  host: api.anam.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Anam.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anam.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Anam.ai
provider_slug: anamai
slug: anamai-domain-security
source_filename: anamai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anam.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 18:31:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.anam.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:11:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: anam.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anamai/security/anamai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Avatars
- Conversational AI
- Real-Time Video
- WebRTC
- Digital Humans
- Generative AI
---
