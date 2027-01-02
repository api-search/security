---
api_specs:
- filename: speko-agents-api-openapi.yml
  format: yaml
  label: Speko Agents API
  slug: speko-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speko/openapi/speko-agents-api-openapi.yml
- filename: speko-providers-api-openapi.yml
  format: yaml
  label: Speko Providers API
  slug: speko-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speko/openapi/speko-providers-api-openapi.yml
- filename: speko-telephony-api-openapi.yml
  format: yaml
  label: Speko Telephony API
  slug: speko-telephony-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speko/openapi/speko-telephony-api-openapi.yml
- filename: speko-voice-api-openapi.yml
  format: yaml
  label: Speko Voice API
  slug: speko-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speko/openapi/speko-voice-api-openapi.yml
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
  dnssec_validated: true
  domain: speko.dev
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 16:28:53 2027 GMT
  host: speko.dev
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
- cert_expires: Feb 11 02:00:33 2027 GMT
  host: docs.speko.dev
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
- cert_expires: Feb  3 02:35:31 2027 GMT
  host: api.speko.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Speko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Speko, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Speko
provider_slug: speko
slug: speko-domain-security
source_filename: speko-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: speko.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 16:28:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.speko.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:00:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.speko.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 02:35:31 2027 GMT\n  hsts: null\ndomains:\n- domain: speko.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speko/security/speko-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Voice
- Voice AI
- Speech-to-Text
- Text-to-Speech
- LLM
- Telephony
- API Gateway
- Conversational AI
- Developer Tools
- AI Infrastructure
---
