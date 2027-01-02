---
api_specs:
- filename: clicknote-io-events-api-openapi.yml
  format: yaml
  label: ClickNote Events API
  slug: clicknote-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-events-api-openapi.yml
- filename: clicknote-io-notes-api-openapi.yml
  format: yaml
  label: ClickNote Notes API
  slug: clicknote-io-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-notes-api-openapi.yml
- filename: clicknote-io-openapi-json-api-openapi.yml
  format: yaml
  label: ClickNote Openapi.json API
  slug: clicknote-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-openapi-json-api-openapi.yml
- filename: clicknote-io-projects-api-openapi.yml
  format: yaml
  label: ClickNote Projects API
  slug: clicknote-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-projects-api-openapi.yml
- filename: clicknote-io-replies-api-openapi.yml
  format: yaml
  label: ClickNote Replies API
  slug: clicknote-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-replies-api-openapi.yml
- filename: clicknote-io-rounds-api-openapi.yml
  format: yaml
  label: ClickNote Rounds API
  slug: clicknote-io-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-rounds-api-openapi.yml
- filename: clicknote-io-webhooks-api-openapi.yml
  format: yaml
  label: ClickNote Webhooks API
  slug: clicknote-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-webhooks-api-openapi.yml
- filename: clicknote-io-workspace-api-openapi.yml
  format: yaml
  label: ClickNote Workspace API
  slug: clicknote-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clicknote.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 17:29:41 2027 GMT
  host: clicknote.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ClickNote Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClickNote, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ClickNote
provider_slug: clicknote-io
slug: clicknote-io-domain-security
source_filename: clicknote-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clicknote.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:29:41 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: clicknote.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clicknote-io/security/clicknote-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Website Feedback
- Visual Feedback
- Bug Reporting
- Agencies
- Webhook
- MCP
- White Label
---
