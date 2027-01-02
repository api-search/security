---
api_specs:
- filename: blinkvm-dev-admin-api-openapi.yml
  format: yaml
  label: BlinkVM Admin API
  slug: blinkvm-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-admin-api-openapi.yml
- filename: blinkvm-dev-agent-api-openapi.yml
  format: yaml
  label: BlinkVM Agent API
  slug: blinkvm-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-agent-api-openapi.yml
- filename: blinkvm-dev-audit-api-openapi.yml
  format: yaml
  label: BlinkVM Audit API
  slug: blinkvm-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-audit-api-openapi.yml
- filename: blinkvm-dev-connections-api-openapi.yml
  format: yaml
  label: BlinkVM Connections API
  slug: blinkvm-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-connections-api-openapi.yml
- filename: blinkvm-dev-hosted-api-openapi.yml
  format: yaml
  label: BlinkVM Hosted API
  slug: blinkvm-dev-hosted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-hosted-api-openapi.yml
- filename: blinkvm-dev-models-api-openapi.yml
  format: yaml
  label: BlinkVM Models API
  slug: blinkvm-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-models-api-openapi.yml
- filename: blinkvm-dev-openapi-json-api-openapi.yml
  format: yaml
  label: BlinkVM Openapi.json API
  slug: blinkvm-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-openapi-json-api-openapi.yml
- filename: blinkvm-dev-preview-api-openapi.yml
  format: yaml
  label: BlinkVM Preview API
  slug: blinkvm-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-preview-api-openapi.yml
- filename: blinkvm-dev-registries-api-openapi.yml
  format: yaml
  label: BlinkVM Registries API
  slug: blinkvm-dev-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-registries-api-openapi.yml
- filename: blinkvm-dev-sandboxes-api-openapi.yml
  format: yaml
  label: BlinkVM Sandboxes API
  slug: blinkvm-dev-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-sandboxes-api-openapi.yml
- filename: blinkvm-dev-secrets-api-openapi.yml
  format: yaml
  label: BlinkVM Secrets API
  slug: blinkvm-dev-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-secrets-api-openapi.yml
- filename: blinkvm-dev-sessions-api-openapi.yml
  format: yaml
  label: BlinkVM Sessions API
  slug: blinkvm-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-sessions-api-openapi.yml
- filename: blinkvm-dev-sizes-api-openapi.yml
  format: yaml
  label: BlinkVM Sizes API
  slug: blinkvm-dev-sizes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-sizes-api-openapi.yml
- filename: blinkvm-dev-snapshots-api-openapi.yml
  format: yaml
  label: BlinkVM Snapshots API
  slug: blinkvm-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-snapshots-api-openapi.yml
- filename: blinkvm-dev-templates-api-openapi.yml
  format: yaml
  label: BlinkVM Templates API
  slug: blinkvm-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-templates-api-openapi.yml
- filename: blinkvm-dev-tokens-api-openapi.yml
  format: yaml
  label: BlinkVM Tokens API
  slug: blinkvm-dev-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-tokens-api-openapi.yml
- filename: blinkvm-dev-usage-api-openapi.yml
  format: yaml
  label: BlinkVM Usage API
  slug: blinkvm-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-usage-api-openapi.yml
- filename: blinkvm-dev-volumes-api-openapi.yml
  format: yaml
  label: BlinkVM Volumes API
  slug: blinkvm-dev-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-volumes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blinkvm.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 23:47:47 2027 GMT
  host: blinkvm.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BlinkVM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlinkVM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BlinkVM
provider_slug: blinkvm-dev
slug: blinkvm-dev-domain-security
source_filename: blinkvm-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blinkvm.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:47:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blinkvm.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blinkvm-dev/security/blinkvm-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sandbox
- AI Agents
- GitHub Actions
- CI/CD
- Virtual Machines
- Firecracker
- MCP
- Developer Tools
- Cloud Infrastructure
---
