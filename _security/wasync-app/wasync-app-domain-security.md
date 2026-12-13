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
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wasync.app
  spf: true
hosts:
- cert_expires: Jan 12 15:01:16 2027 GMT
  host: wasync.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WASync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WASync, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WASync
provider_slug: wasync-app
slug: wasync-app-domain-security
source_filename: wasync-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wasync.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 15:01:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wasync.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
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
