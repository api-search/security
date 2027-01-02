---
api_specs:
- filename: octri-dev-changelog-api-openapi.yml
  format: yaml
  label: Octri Changelog API
  slug: octri-dev-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-changelog-api-openapi.yml
- filename: octri-dev-docs-api-openapi.yml
  format: yaml
  label: Octri Docs API
  slug: octri-dev-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-docs-api-openapi.yml
- filename: octri-dev-github-api-openapi.yml
  format: yaml
  label: Octri GitHub API
  slug: octri-dev-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-github-api-openapi.yml
- filename: octri-dev-mcp-api-openapi.yml
  format: yaml
  label: Octri MCP API
  slug: octri-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-mcp-api-openapi.yml
- filename: octri-dev-meta-api-openapi.yml
  format: yaml
  label: Octri Meta API
  slug: octri-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-meta-api-openapi.yml
- filename: octri-dev-monitoring-api-openapi.yml
  format: yaml
  label: Octri Monitoring API
  slug: octri-dev-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-monitoring-api-openapi.yml
- filename: octri-dev-projects-api-openapi.yml
  format: yaml
  label: Octri Projects API
  slug: octri-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-projects-api-openapi.yml
- filename: octri-dev-sdk-api-openapi.yml
  format: yaml
  label: Octri SDK API
  slug: octri-dev-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-sdk-api-openapi.yml
- filename: octri-dev-specs-api-openapi.yml
  format: yaml
  label: Octri Specs API
  slug: octri-dev-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-specs-api-openapi.yml
- filename: octri-dev-status-page-api-openapi.yml
  format: yaml
  label: Octri Status Page API
  slug: octri-dev-status-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-status-page-api-openapi.yml
- filename: octri-dev-webhooks-api-openapi.yml
  format: yaml
  label: Octri Webhooks API
  slug: octri-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-webhooks-api-openapi.yml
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
  domain: octri.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 04:20:23 2027 GMT
  host: octri.dev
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
- cert_expires: Feb 21 04:20:23 2027 GMT
  host: api.octri.dev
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
- cert_expires: Feb  8 18:33:43 2027 GMT
  host: mcp.octri.dev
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
name: Octri Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octri, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Octri
provider_slug: octri-dev
slug: octri-dev-domain-security
source_filename: octri-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: octri.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:20:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.octri.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:20:23 2027 GMT\n  hsts: null\n- host: mcp.octri.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:33:43 2027 GMT\n  hsts: null\ndomains:\n- domain: octri.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/octri-dev/security/octri-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- OpenAPI
- Documentation
- SDK
- Monitoring
- MCP
- API Tooling
- API Documentation
- SDK Generation
- API Monitoring
- SDK Monitoring
---
