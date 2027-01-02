---
api_specs:
- filename: tradeit-app-brokerageconnection-api-openapi.yml
  format: yaml
  label: Trade It Brokerage Connection API
  slug: tradeit-app-brokerageconnection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-brokerageconnection-api-openapi.yml
- filename: tradeit-app-partner-api-openapi.yml
  format: yaml
  label: Trade It Partner API
  slug: tradeit-app-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-partner-api-openapi.yml
- filename: tradeit-app-tool-api-openapi.yml
  format: yaml
  label: Trade It Tool API
  slug: tradeit-app-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-tool-api-openapi.yml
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
  domain: tradeit.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
  - postman
hosts:
- cert_expires: Mar  7 10:24:49 2027 GMT
  host: tradeit.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 23:50:43 2027 GMT
  host: api.tradeit.app
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Trade It Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trade It, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trade It
provider_slug: tradeit-app
slug: tradeit-app-domain-security
source_filename: tradeit-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradeit.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:24:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tradeit.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:50:43 2027 GMT\n  hsts: null\ndomains:\n- domain: tradeit.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradeit-app/security/tradeit-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Brokerage API
- Trading SDK
- AI Integration
- Embedded trading
- Discord Bot
- ChatGPT integration
- iOS App
---
