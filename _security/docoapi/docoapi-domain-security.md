---
api_specs:
- filename: docoapi-admin-api-openapi.yml
  format: yaml
  label: Saga Labs Admin API
  slug: docoapi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-admin-api-openapi.yml
- filename: docoapi-auth-api-openapi.yml
  format: yaml
  label: Saga Labs Auth API
  slug: docoapi-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-auth-api-openapi.yml
- filename: docoapi-billing-api-openapi.yml
  format: yaml
  label: Saga Labs Billing API
  slug: docoapi-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-billing-api-openapi.yml
- filename: docoapi-github-api-openapi.yml
  format: yaml
  label: Saga Labs GitHub API
  slug: docoapi-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-github-api-openapi.yml
- filename: docoapi-health-api-openapi.yml
  format: yaml
  label: Saga Labs Health API
  slug: docoapi-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-health-api-openapi.yml
- filename: docoapi-mcp-api-openapi.yml
  format: yaml
  label: Saga Labs MCP API
  slug: docoapi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-mcp-api-openapi.yml
- filename: docoapi-portal-api-openapi.yml
  format: yaml
  label: Saga Labs Portal API
  slug: docoapi-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-portal-api-openapi.yml
- filename: docoapi-portal-search-api-openapi.yml
  format: yaml
  label: Saga Labs Portal Search API
  slug: docoapi-portal-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-portal-search-api-openapi.yml
- filename: docoapi-projects-api-openapi.yml
  format: yaml
  label: Saga Labs Projects API
  slug: docoapi-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-projects-api-openapi.yml
- filename: docoapi-proxy-api-openapi.yml
  format: yaml
  label: Saga Labs Proxy API
  slug: docoapi-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-proxy-api-openapi.yml
- filename: docoapi-users-api-openapi.yml
  format: yaml
  label: Saga Labs Users API
  slug: docoapi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-users-api-openapi.yml
- filename: docoapi-webhooks-api-openapi.yml
  format: yaml
  label: Saga Labs Webhooks API
  slug: docoapi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-webhooks-api-openapi.yml
- filename: docoapi-workspaces-api-openapi.yml
  format: yaml
  label: Saga Labs Workspaces API
  slug: docoapi-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docoapi/openapi/docoapi-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docoapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 22:44:55 2027 GMT
  host: docoapi.com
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
name: Saga Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saga Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Saga Labs
provider_slug: docoapi
slug: docoapi-domain-security
source_filename: docoapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docoapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 22:44:55 2027 GMT\n  hsts: false\ndomains:\n- domain: docoapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docoapi/security/docoapi-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- API Documentation
- Developer Tools
- Software-as-a-Service
- FastAPI
---
