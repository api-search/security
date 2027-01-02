---
api_specs:
- filename: lance-app-lance-appicon-api-openapi.yml
  format: yaml
  label: Lance Lance.appicon API
  slug: lance-app-lance-appicon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-appicon-api-openapi.yml
- filename: lance-app-lance-appstore-api-openapi.yml
  format: yaml
  label: Lance Lance.appstore API
  slug: lance-app-lance-appstore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-appstore-api-openapi.yml
- filename: lance-app-lance-artifacts-api-openapi.yml
  format: yaml
  label: Lance Lance.artifacts API
  slug: lance-app-lance-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-artifacts-api-openapi.yml
- filename: lance-app-lance-chat-api-openapi.yml
  format: yaml
  label: Lance Lance.chat API
  slug: lance-app-lance-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-chat-api-openapi.yml
- filename: lance-app-lance-health-api-openapi.yml
  format: yaml
  label: Lance Lance.health API
  slug: lance-app-lance-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-health-api-openapi.yml
- filename: lance-app-lance-history-api-openapi.yml
  format: yaml
  label: Lance Lance.history API
  slug: lance-app-lance-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-history-api-openapi.yml
- filename: lance-app-lance-status-api-openapi.yml
  format: yaml
  label: Lance Lance.status API
  slug: lance-app-lance-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-status-api-openapi.yml
- filename: lance-app-lance-token-api-openapi.yml
  format: yaml
  label: Lance Lance.token API
  slug: lance-app-lance-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-token-api-openapi.yml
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
  domain: lance.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 13:31:50 2027 GMT
  host: lance.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 16:48:20 2027 GMT
  host: www.lance.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 21:28:07 2027 GMT
  host: api.lance.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lance
provider_slug: lance-app
slug: lance-app-domain-security
source_filename: lance-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lance.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 13:31:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.lance.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:48:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lance.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 21:28:07 2027 GMT\n  hsts: null\ndomains:\n- domain: lance.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lance-app/security/lance-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- App Store
- Automation
- iOS
- MCP
---
