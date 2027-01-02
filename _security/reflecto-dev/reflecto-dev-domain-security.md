---
api_specs:
- filename: reflecto-dev-devices-api-openapi.yml
  format: yaml
  label: Reflecto Devices API
  slug: reflecto-dev-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-devices-api-openapi.yml
- filename: reflecto-dev-interactions-api-openapi.yml
  format: yaml
  label: Reflecto Interactions API
  slug: reflecto-dev-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-interactions-api-openapi.yml
- filename: reflecto-dev-pushover-compatibility-api-openapi.yml
  format: yaml
  label: Reflecto Pushover compatibility API
  slug: reflecto-dev-pushover-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-pushover-compatibility-api-openapi.yml
- filename: reflecto-dev-reminders-api-openapi.yml
  format: yaml
  label: Reflecto Reminders API
  slug: reflecto-dev-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-reminders-api-openapi.yml
- filename: reflecto-dev-send-api-openapi.yml
  format: yaml
  label: Reflecto Send API
  slug: reflecto-dev-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-send-api-openapi.yml
- filename: reflecto-dev-sms-assistant-api-openapi.yml
  format: yaml
  label: Reflecto SMS (assistant) API
  slug: reflecto-dev-sms-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflecto-dev/openapi/reflecto-dev-sms-assistant-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reflecto.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 16:19:24 2027 GMT
  host: reflecto.dev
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
- cert_expires: Feb  9 08:04:32 2027 GMT
  host: docs.reflecto.dev
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  6 11:46:20 2027 GMT
  host: api.reflecto.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reflecto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reflecto, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Reflecto
provider_slug: reflecto-dev
slug: reflecto-dev-domain-security
source_filename: reflecto-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reflecto.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:19:24 2027 GMT\n  hsts: null\n- host: docs.reflecto.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:04:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.reflecto.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:46:20 2027 GMT\n  hsts: null\ndomains:\n- domain: reflecto.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reflecto-dev/security/reflecto-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Notification
- Encryption
- Cross-Device
- Open Source
---
