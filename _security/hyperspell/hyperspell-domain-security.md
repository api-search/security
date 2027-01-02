---
api_specs:
- filename: hyperspell-actions-api-openapi.yml
  format: yaml
  label: Hyperspell Actions API
  slug: hyperspell-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-actions-api-openapi.yml
- filename: hyperspell-authentication-api-openapi.yml
  format: yaml
  label: Hyperspell Authentication API
  slug: hyperspell-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-authentication-api-openapi.yml
- filename: hyperspell-connections-api-openapi.yml
  format: yaml
  label: Hyperspell Connections API
  slug: hyperspell-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-connections-api-openapi.yml
- filename: hyperspell-device-auth-api-openapi.yml
  format: yaml
  label: Hyperspell Device Auth API
  slug: hyperspell-device-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-device-auth-api-openapi.yml
- filename: hyperspell-emotional-state-api-openapi.yml
  format: yaml
  label: Hyperspell Emotional State API
  slug: hyperspell-emotional-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-emotional-state-api-openapi.yml
- filename: hyperspell-entities-api-openapi.yml
  format: yaml
  label: Hyperspell Entities API
  slug: hyperspell-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-entities-api-openapi.yml
- filename: hyperspell-evaluation-api-openapi.yml
  format: yaml
  label: Hyperspell Evaluation API
  slug: hyperspell-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-evaluation-api-openapi.yml
- filename: hyperspell-folder-policies-api-openapi.yml
  format: yaml
  label: Hyperspell Folder Policies API
  slug: hyperspell-folder-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-folder-policies-api-openapi.yml
- filename: hyperspell-folders-api-openapi.yml
  format: yaml
  label: Hyperspell Folders API
  slug: hyperspell-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-folders-api-openapi.yml
- filename: hyperspell-integrations-api-openapi.yml
  format: yaml
  label: Hyperspell Integrations API
  slug: hyperspell-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-integrations-api-openapi.yml
- filename: hyperspell-live-api-openapi.yml
  format: yaml
  label: Hyperspell Live API
  slug: hyperspell-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-live-api-openapi.yml
- filename: hyperspell-memories-api-openapi.yml
  format: yaml
  label: Hyperspell Memories API
  slug: hyperspell-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-memories-api-openapi.yml
- filename: hyperspell-messages-api-openapi.yml
  format: yaml
  label: Hyperspell Messages API
  slug: hyperspell-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-messages-api-openapi.yml
- filename: hyperspell-oauth-api-openapi.yml
  format: yaml
  label: Hyperspell OAuth API
  slug: hyperspell-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-oauth-api-openapi.yml
- filename: hyperspell-traces-api-openapi.yml
  format: yaml
  label: Hyperspell Traces API
  slug: hyperspell-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-traces-api-openapi.yml
- filename: hyperspell-users-api-openapi.yml
  format: yaml
  label: Hyperspell Users API
  slug: hyperspell-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-users-api-openapi.yml
- filename: hyperspell-vault-api-openapi.yml
  format: yaml
  label: Hyperspell Vault API
  slug: hyperspell-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-vault-api-openapi.yml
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
  domain: hyperspell.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Mar 15 23:20:55 2027 GMT
  host: www.hyperspell.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 21:34:47 2027 GMT
  host: docs.hyperspell.com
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
- cert_expires: Jan 29 13:22:46 2027 GMT
  host: api.hyperspell.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hyperspell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hyperspell, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hyperspell
provider_slug: hyperspell
slug: hyperspell-domain-security
source_filename: hyperspell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hyperspell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:20:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.hyperspell.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:34:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hyperspell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:22:46 2027 GMT\n  hsts: null\ndomains:\n- domain: hyperspell.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperspell/security/hyperspell-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Memory
- Retrieval
- Search
- Knowledge Management
- MCP
- Agents
---
