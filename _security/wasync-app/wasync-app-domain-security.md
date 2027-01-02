---
api_specs:
- filename: wasync-app-account-api-openapi.yml
  format: yaml
  label: WASync Account API
  slug: wasync-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-account-api-openapi.yml
- filename: wasync-app-connections-api-openapi.yml
  format: yaml
  label: WASync Connections API
  slug: wasync-app-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-connections-api-openapi.yml
- filename: wasync-app-messages-api-openapi.yml
  format: yaml
  label: WASync Messages API
  slug: wasync-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-messages-api-openapi.yml
- filename: wasync-app-reports-api-openapi.yml
  format: yaml
  label: WASync Reports API
  slug: wasync-app-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-reports-api-openapi.yml
- filename: wasync-app-webhook-api-openapi.yml
  format: yaml
  label: WASync Webhook API
  slug: wasync-app-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wasync.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 13:30:38 2027 GMT
  host: wasync.app
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 25 23:17:15 2027 GMT
  host: developers.wasync.app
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
- cert_expires: Jan 25 23:17:15 2027 GMT
  host: cloudapi.wasync.app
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WASync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WASync, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WASync
provider_slug: wasync-app
slug: wasync-app-domain-security
source_filename: wasync-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wasync.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:30:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.wasync.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:17:15 2027 GMT\n  hsts: false\n- host: cloudapi.wasync.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:17:15 2027 GMT\n  hsts: false\ndomains:\n- domain: wasync.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  -\
  \ google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wasync-app/security/wasync-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- WhatsApp
- CRM
- Integration
- Bitrix24
- Pipedrive
---
