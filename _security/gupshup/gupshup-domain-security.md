---
api_specs:
- filename: gupshup-messaging-api-openapi.yml
  format: yaml
  label: Gupshup Messaging API
  slug: gupshup-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gupshup/openapi/gupshup-messaging-api-openapi.yml
- filename: gupshup-opt-in-api-openapi.yml
  format: yaml
  label: Gupshup Opt-In API
  slug: gupshup-opt-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gupshup/openapi/gupshup-opt-in-api-openapi.yml
- filename: gupshup-templates-api-openapi.yml
  format: yaml
  label: Gupshup Templates API
  slug: gupshup-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gupshup/openapi/gupshup-templates-api-openapi.yml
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
  domain: gupshup.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - miro
  - postman
hosts:
- cert_expires: May 13 23:59:59 2027 GMT
  host: www.gupshup.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 16:52:26 2027 GMT
  host: docs.gupshup.io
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
- cert_expires: Jun 30 00:16:42 2027 GMT
  host: api.gupshup.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gupshup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gupshup, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gupshup
provider_slug: gupshup
slug: gupshup-domain-security
source_filename: gupshup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gupshup.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.gupshup.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:52:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gupshup.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 00:16:42 2027 GMT\n  hsts: null\ndomains:\n- domain: gupshup.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gupshup/security/gupshup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- WhatsApp
- Conversational AI
- CPaaS
- SMS
- RCS
- India
- Chatbots
- Business Messaging
- Communications
---
