---
api_specs:
- filename: krisp-sdk-distribution-api-openapi.yml
  format: yaml
  label: Krisp SDK Distribution API
  slug: krisp-sdk-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/krisp/openapi/krisp-sdk-distribution-api-openapi.yml
- filename: krisp-voice-translation-api-openapi.yml
  format: yaml
  label: Krisp Voice Translation API
  slug: krisp-voice-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/krisp/openapi/krisp-voice-translation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: krisp.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - postman
  - zoom
hosts:
- cert_expires: Feb  8 15:16:18 2027 GMT
  host: krisp.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 10:13:51 2027 GMT
  host: api.developers.krisp.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Krisp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Krisp, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Krisp
provider_slug: krisp
slug: krisp-domain-security
source_filename: krisp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: krisp.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:16:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.developers.krisp.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:13:51 2027 GMT\n  hsts: null\ndomains:\n- domain: krisp.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - postman\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/krisp/security/krisp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Voice AI
- Speech
- Audio
- Noise Cancellation
- Speech Translation
- Real-Time Communication
- WebRTC
- Conversational AI
- SDK
- Machine Learning
- Real-Time
---
