---
api_specs:
- filename: mocklet-io-admin-api-openapi.yml
  format: yaml
  label: Mocklet Admin API
  slug: mocklet-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-admin-api-openapi.yml
- filename: mocklet-io-auth-api-openapi.yml
  format: yaml
  label: Mocklet Auth API
  slug: mocklet-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-auth-api-openapi.yml
- filename: mocklet-io-contracts-api-openapi.yml
  format: yaml
  label: Mocklet Contracts API
  slug: mocklet-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-contracts-api-openapi.yml
- filename: mocklet-io-management-api-openapi.yml
  format: yaml
  label: Mocklet Management API
  slug: mocklet-io-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-management-api-openapi.yml
- filename: mocklet-io-oauth-api-openapi.yml
  format: yaml
  label: Mocklet OAuth API
  slug: mocklet-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-oauth-api-openapi.yml
- filename: mocklet-io-runner-api-openapi.yml
  format: yaml
  label: Mocklet Runner API
  slug: mocklet-io-runner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-runner-api-openapi.yml
- filename: mocklet-io-setup-api-openapi.yml
  format: yaml
  label: Mocklet Setup API
  slug: mocklet-io-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-setup-api-openapi.yml
- filename: mocklet-io-sharing-api-openapi.yml
  format: yaml
  label: Mocklet Sharing API
  slug: mocklet-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-sharing-api-openapi.yml
- filename: mocklet-io-stats-api-openapi.yml
  format: yaml
  label: Mocklet Stats API
  slug: mocklet-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-stats-api-openapi.yml
- filename: mocklet-io-templates-api-openapi.yml
  format: yaml
  label: Mocklet Templates API
  slug: mocklet-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-templates-api-openapi.yml
- filename: mocklet-io-workspaces-api-openapi.yml
  format: yaml
  label: Mocklet Workspaces API
  slug: mocklet-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mocklet.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 08:28:30 2027 GMT
  host: mocklet.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mocklet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mocklet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mocklet
provider_slug: mocklet-io
slug: mocklet-io-domain-security
source_filename: mocklet-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mocklet.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:28:30 2027 GMT\n  hsts: false\ndomains:\n- domain: mocklet.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mocklet-io/security/mocklet-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- API Mocking
- Mock Servers
- HAR
- Testing
- API Contracts
- MCP
- Developer Tools
- Self-Hosted
---
