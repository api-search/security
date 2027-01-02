---
api_specs:
- filename: reactor-helios-asyncapi.yml
  format: yaml
  label: Reactor Realtime Video API
  slug: reactor-realtime-video-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/reactor/asyncapi/reactor-helios-asyncapi.yml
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
  domain: reactor.inc
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: Jan 23 09:31:18 2027 GMT
  host: reactor.inc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 03:45:28 2027 GMT
  host: docs.reactor.inc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: api.reactor.inc
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reactor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reactor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Reactor
provider_slug: reactor
slug: reactor-domain-security
source_filename: reactor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reactor.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:31:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.reactor.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 03:45:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.reactor.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: reactor.inc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/reactor/security/reactor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Generative AI
- Real-Time
- WebRTC
- Streaming
- SDK
- Media
---
