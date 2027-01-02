---
api_specs:
- filename: voiceitt-websockets-asyncapi.yml
  format: yaml
  label: Voiceitt WebSockets API
  slug: voiceitt-websockets-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/voiceitt/asyncapi/voiceitt-websockets-asyncapi.yml
- filename: voiceitt-auth-api-openapi.yml
  format: yaml
  label: Voiceitt Auth API
  slug: voiceitt-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voiceitt/openapi/voiceitt-auth-api-openapi.yml
- filename: voiceitt-rec-api-openapi.yml
  format: yaml
  label: Voiceitt Rec API
  slug: voiceitt-rec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voiceitt/openapi/voiceitt-rec-api-openapi.yml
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
  domain: voiceitt.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  6 11:39:10 2027 GMT
  host: voiceitt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: voiceitt-si-api.readme.io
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
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: web.voiceitt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Voiceitt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voiceitt, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Voiceitt
provider_slug: voiceitt
slug: voiceitt-domain-security
source_filename: voiceitt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voiceitt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:39:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: voiceitt-si-api.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: web.voiceitt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: voiceitt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voiceitt/security/voiceitt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Speech Recognition
- Speech-to-Text
- Voice
- Accessibility
- Assistive Technology
- Artificial Intelligence
- Transcription
- Captioning
- Company
- Real-Time
---
