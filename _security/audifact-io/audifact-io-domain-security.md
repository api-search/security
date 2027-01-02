---
api_specs:
- filename: audifact-io-account-api-openapi.yml
  format: yaml
  label: Audifact Account API
  slug: audifact-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-account-api-openapi.yml
- filename: audifact-io-admin-api-openapi.yml
  format: yaml
  label: Audifact Admin API
  slug: audifact-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-admin-api-openapi.yml
- filename: audifact-io-agents-api-openapi.yml
  format: yaml
  label: Audifact Agents API
  slug: audifact-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-agents-api-openapi.yml
- filename: audifact-io-auth-api-openapi.yml
  format: yaml
  label: Audifact Auth API
  slug: audifact-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-auth-api-openapi.yml
- filename: audifact-io-events-api-openapi.yml
  format: yaml
  label: Audifact Events API
  slug: audifact-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-events-api-openapi.yml
- filename: audifact-io-explorer-api-openapi.yml
  format: yaml
  label: Audifact Explorer API
  slug: audifact-io-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-explorer-api-openapi.yml
- filename: audifact-io-internal-api-openapi.yml
  format: yaml
  label: Audifact Internal API
  slug: audifact-io-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-internal-api-openapi.yml
- filename: audifact-io-ledger-api-openapi.yml
  format: yaml
  label: Audifact Ledger API
  slug: audifact-io-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-ledger-api-openapi.yml
- filename: audifact-io-mcp-api-openapi.yml
  format: yaml
  label: Audifact MCP API
  slug: audifact-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-mcp-api-openapi.yml
- filename: audifact-io-org-api-openapi.yml
  format: yaml
  label: Audifact Org API
  slug: audifact-io-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-org-api-openapi.yml
- filename: audifact-io-verification-api-openapi.yml
  format: yaml
  label: Audifact Verification API
  slug: audifact-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-verification-api-openapi.yml
- filename: audifact-io-web-api-openapi.yml
  format: yaml
  label: Audifact Web API
  slug: audifact-io-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-web-api-openapi.yml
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
  domain: audifact.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 17:39:20 2027 GMT
  host: audifact.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Audifact Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Audifact, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Audifact
provider_slug: audifact-io
slug: audifact-io-domain-security
source_filename: audifact-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audifact.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:39:20 2027 GMT\n  hsts: null\ndomains:\n- domain: audifact.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audifact-io/security/audifact-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Auditing
- Ledger
- Compliance
- Agents
- Platform
---
