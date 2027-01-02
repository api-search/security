---
api_specs:
- filename: speechify-audio-api-openapi.yml
  format: yaml
  label: Speechify Audio API
  slug: speechify-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speechify/openapi/speechify-audio-api-openapi.yml
- filename: speechify-voices-api-openapi.yml
  format: yaml
  label: Speechify Voices API
  slug: speechify-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speechify/openapi/speechify-voices-api-openapi.yml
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
  domain: speechify.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Feb 15 02:41:13 2027 GMT
  host: speechify.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 16:27:15 2027 GMT
  host: docs.sws.speechify.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 01:43:23 2027 GMT
  host: api.sws.speechify.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Speechify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Speechify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Speechify
provider_slug: speechify
slug: speechify-domain-security
source_filename: speechify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: speechify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 02:41:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sws.speechify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:27:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.sws.speechify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 01:43:23 2027 GMT\n  hsts: null\ndomains:\n- domain: speechify.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - slack\n  - stripe\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speechify/security/speechify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Text-to-Speech
- Voice
- Speech Synthesis
- Voice Cloning
---
