---
api_specs:
- filename: smallest-ai-streaming-api-openapi.yml
  format: yaml
  label: Smallest AI Streaming API
  slug: smallest-ai-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallest-ai/openapi/smallest-ai-streaming-api-openapi.yml
- filename: smallest-ai-text-to-speech-api-openapi.yml
  format: yaml
  label: Smallest AI Text to Speech API
  slug: smallest-ai-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallest-ai/openapi/smallest-ai-text-to-speech-api-openapi.yml
- filename: smallest-ai-voices-api-openapi.yml
  format: yaml
  label: Smallest AI Voices API
  slug: smallest-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallest-ai/openapi/smallest-ai-voices-api-openapi.yml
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
  domain: smallest.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
hosts:
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: smallest.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 23:57:56 2027 GMT
  host: atoms-docs.smallest.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 01:00:13 2027 GMT
  host: atoms-api.smallest.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smallest AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smallest AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Smallest AI
provider_slug: smallest-ai
slug: smallest-ai-domain-security
source_filename: smallest-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smallest.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: false\n- host: atoms-docs.smallest.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:57:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: atoms-api.smallest.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 01:00:13 2027 GMT\n  hsts: false\ndomains:\n- domain: smallest.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smallest-ai/security/smallest-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Text-to-Speech
- Voice
- Real-Time
- Voice Agents
---
