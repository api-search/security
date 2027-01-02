---
api_specs:
- filename: sentinelx-app-admin-api-openapi.yml
  format: yaml
  label: SentinelX Admin API
  slug: sentinelx-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-admin-api-openapi.yml
- filename: sentinelx-app-auth-api-openapi.yml
  format: yaml
  label: SentinelX Auth API
  slug: sentinelx-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-auth-api-openapi.yml
- filename: sentinelx-app-billing-api-openapi.yml
  format: yaml
  label: SentinelX Billing API
  slug: sentinelx-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-billing-api-openapi.yml
- filename: sentinelx-app-contract-api-openapi.yml
  format: yaml
  label: SentinelX Contract API
  slug: sentinelx-app-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-contract-api-openapi.yml
- filename: sentinelx-app-dashboard-api-openapi.yml
  format: yaml
  label: SentinelX Dashboard API
  slug: sentinelx-app-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-dashboard-api-openapi.yml
- filename: sentinelx-app-file-links-api-openapi.yml
  format: yaml
  label: SentinelX File Links API
  slug: sentinelx-app-file-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-file-links-api-openapi.yml
- filename: sentinelx-app-hub-api-openapi.yml
  format: yaml
  label: SentinelX Hub API
  slug: sentinelx-app-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-hub-api-openapi.yml
- filename: sentinelx-app-integrations-api-openapi.yml
  format: yaml
  label: SentinelX Integrations API
  slug: sentinelx-app-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-integrations-api-openapi.yml
- filename: sentinelx-app-keys-api-openapi.yml
  format: yaml
  label: SentinelX Keys API
  slug: sentinelx-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-keys-api-openapi.yml
- filename: sentinelx-app-op-api-openapi.yml
  format: yaml
  label: SentinelX Op API
  slug: sentinelx-app-op-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-op-api-openapi.yml
- filename: sentinelx-app-openapi-json-api-openapi.yml
  format: yaml
  label: SentinelX Openapi.json API
  slug: sentinelx-app-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-openapi-json-api-openapi.yml
- filename: sentinelx-app-ops-api-openapi.yml
  format: yaml
  label: SentinelX Ops API
  slug: sentinelx-app-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-ops-api-openapi.yml
- filename: sentinelx-app-support-api-openapi.yml
  format: yaml
  label: SentinelX Support API
  slug: sentinelx-app-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-support-api-openapi.yml
- filename: sentinelx-app-tool-api-openapi.yml
  format: yaml
  label: SentinelX Tool API
  slug: sentinelx-app-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-tool-api-openapi.yml
- filename: sentinelx-app-tools-api-openapi.yml
  format: yaml
  label: SentinelX Tools API
  slug: sentinelx-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-tools-api-openapi.yml
- filename: sentinelx-app-well-known-api-openapi.yml
  format: yaml
  label: SentinelX .well Known API
  slug: sentinelx-app-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentinelx-app/openapi/sentinelx-app-well-known-api-openapi.yml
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
  domain: sentinelx.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 23 03:04:13 2027 GMT
  host: sentinelx.app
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
- cert_expires: Jan 23 03:04:13 2027 GMT
  host: mcp.sentinelx.app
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SentinelX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SentinelX, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SentinelX
provider_slug: sentinelx-app
slug: sentinelx-app-domain-security
source_filename: sentinelx-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sentinelx.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:04:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.sentinelx.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:04:13 2027 GMT\n  hsts: false\ndomains:\n- domain: sentinelx.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentinelx-app/security/sentinelx-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Cloud
- Managed Platform
- Server Automation
- Open Source
---
