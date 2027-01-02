---
api_specs:
- filename: fellow-action-items-api-openapi.yml
  format: yaml
  label: Fellow Action Items API
  slug: fellow-action-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fellow/openapi/fellow-action-items-api-openapi.yml
- filename: fellow-notes-api-openapi.yml
  format: yaml
  label: Fellow Notes API
  slug: fellow-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fellow/openapi/fellow-notes-api-openapi.yml
- filename: fellow-recordings-api-openapi.yml
  format: yaml
  label: Fellow Recordings API
  slug: fellow-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fellow/openapi/fellow-recordings-api-openapi.yml
- filename: fellow-users-api-openapi.yml
  format: yaml
  label: Fellow Users API
  slug: fellow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fellow/openapi/fellow-users-api-openapi.yml
- filename: fellow-webhooks-api-openapi.yml
  format: yaml
  label: Fellow Webhooks API
  slug: fellow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fellow/openapi/fellow-webhooks-api-openapi.yml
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
  domain: fellow.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 22:57:38 2027 GMT
  host: fellow.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 12:48:53 2027 GMT
  host: developers.fellow.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fellow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fellow, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fellow
provider_slug: fellow
slug: fellow-domain-security
source_filename: fellow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fellow.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 22:57:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.fellow.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:48:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fellow.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fellow/security/fellow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- Meetings
- Artificial Intelligence
- Meeting Notes
- Transcription
- Productivity
- Action Items
- Webhook
- MCP
---
