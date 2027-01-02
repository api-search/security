---
api_specs:
- filename: botanalytics-messages-api-openapi.yml
  format: yaml
  label: Botanalytics Messages API
  slug: botanalytics-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botanalytics/openapi/botanalytics-messages-api-openapi.yml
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
  domain: botanalytics.co
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 21 23:03:22 2027 GMT
  host: botanalytics.co
  hsts: false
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
- cert_expires: Jan 24 19:35:48 2027 GMT
  host: docs.beta.botanalytics.co
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 19:24:23 2027 GMT
  host: api.beta.botanalytics.co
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Botanalytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Botanalytics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Botanalytics
provider_slug: botanalytics
slug: botanalytics-domain-security
source_filename: botanalytics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: botanalytics.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:03:22 2027 GMT\n  hsts: false\n- host: docs.beta.botanalytics.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:35:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.beta.botanalytics.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:24:23 2027 GMT\n  hsts: null\ndomains:\n- domain: botanalytics.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - microsoft\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/botanalytics/security/botanalytics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Conversational Analytics
- Chatbots
- Voice Assistant
- Bot Analytics
- Analytics
- Natural Language Understanding
- Developer Tools
---
