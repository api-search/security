---
api_specs:
- filename: ando-calls-api-openapi.yml
  format: yaml
  label: Ando Calls API
  slug: ando-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-calls-api-openapi.yml
- filename: ando-members-api-openapi.yml
  format: yaml
  label: Ando Members API
  slug: ando-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-members-api-openapi.yml
- filename: ando-messages-api-openapi.yml
  format: yaml
  label: Ando Messages API
  slug: ando-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-messages-api-openapi.yml
- filename: ando-realtime-api-openapi.yml
  format: yaml
  label: Ando Realtime API
  slug: ando-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-realtime-api-openapi.yml
- filename: ando-search-api-openapi.yml
  format: yaml
  label: Ando Search API
  slug: ando-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-search-api-openapi.yml
- filename: ando-webhooks-api-openapi.yml
  format: yaml
  label: Ando Webhooks API
  slug: ando-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-webhooks-api-openapi.yml
- filename: ando-agents-api-openapi.yml
  format: yaml
  label: Ando Agents API
  slug: ando-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-agents-api-openapi.yml
- filename: ando-api-keys-api-openapi.yml
  format: yaml
  label: Ando API Keys API
  slug: ando-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-api-keys-api-openapi.yml
- filename: ando-conversations-api-openapi.yml
  format: yaml
  label: Ando Conversations API
  slug: ando-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-conversations-api-openapi.yml
- filename: ando-files-api-openapi.yml
  format: yaml
  label: Ando Files API
  slug: ando-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-files-api-openapi.yml
- filename: ando-imports-api-openapi.yml
  format: yaml
  label: Ando Imports API
  slug: ando-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-imports-api-openapi.yml
- filename: ando-webhook-sources-api-openapi.yml
  format: yaml
  label: Ando Webhook sources API
  slug: ando-webhook-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ando/openapi/ando-webhook-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ando.so
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 14:04:25 2027 GMT
  host: ando.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 20:26:54 2027 GMT
  host: docs.ando.so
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
- cert_expires: Mar  2 03:26:09 2027 GMT
  host: api.ando.so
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
name: Ando Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ando, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Ando
provider_slug: ando
slug: ando-domain-security
source_filename: ando-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ando.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:04:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.ando.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:26:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ando.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 03:26:09 2027 GMT\n  hsts: null\ndomains:\n- domain: ando.so\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ando/security/ando-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Business Applications
- Messaging
- Team Collaboration
- AI Agents
- Agents
- Developer Tools
- MCP
- Webhook
- Productivity
---
