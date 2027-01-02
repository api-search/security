---
api_specs:
- filename: useaxis-dev-account-api-openapi.yml
  format: yaml
  label: Axis Account API
  slug: useaxis-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-account-api-openapi.yml
- filename: useaxis-dev-jobs-api-openapi.yml
  format: yaml
  label: Axis Jobs API
  slug: useaxis-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-jobs-api-openapi.yml
- filename: useaxis-dev-locks-api-openapi.yml
  format: yaml
  label: Axis Locks API
  slug: useaxis-dev-locks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-locks-api-openapi.yml
- filename: useaxis-dev-mcp-api-openapi.yml
  format: yaml
  label: Axis MCP API
  slug: useaxis-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-mcp-api-openapi.yml
- filename: useaxis-dev-search-api-openapi.yml
  format: yaml
  label: Axis Search API
  slug: useaxis-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-search-api-openapi.yml
- filename: useaxis-dev-team-api-openapi.yml
  format: yaml
  label: Axis Team API
  slug: useaxis-dev-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-team-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: useaxis.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 19:18:49 2027 GMT
  host: useaxis.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Axis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Axis
provider_slug: useaxis-dev
slug: useaxis-dev-domain-security
source_filename: useaxis-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: useaxis.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 19:18:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: useaxis.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/useaxis-dev/security/useaxis-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Coordination
- Multi-Agent
- Code Search
- Open Source
---
