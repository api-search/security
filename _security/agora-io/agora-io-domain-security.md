---
api_specs:
- filename: agora-io-openapi-generated.yml
  format: yaml
  label: Agora API
  slug: agora-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agora-io/openapi/_ae-authored/agora-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "trustasia.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "trustasia.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agora.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - notion
hosts:
- cert_expires: Jun 16 07:46:35 2027 GMT
  host: www.agora.io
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
- cert_expires: Jun 16 07:46:35 2027 GMT
  host: docs.agora.io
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
- cert_expires: Jun 16 07:46:35 2027 GMT
  host: api.agora.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agora, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Agora
provider_slug: agora-io
slug: agora-io-domain-security
source_filename: agora-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agora.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 07:46:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.agora.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 07:46:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.agora.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 16 07:46:35 2027 GMT\n  hsts: null\ndomains:\n- domain: agora.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"trustasia.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"trustasia.com\"\n  - 0 issue\
  \ \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agora-io/security/agora-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real-Time Engagement
- Voice
- Video
- Signaling
- Conversational AI
- Streaming
- Chat
- Cloud Recording
- WebRTC
- Communications Platform
- Real-Time
---
