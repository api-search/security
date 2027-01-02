---
api_specs:
- filename: ci-hub-assets-api-openapi.yml
  format: yaml
  label: CI HUB Assets API
  slug: ci-hub-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ci-hub/openapi/ci-hub-assets-api-openapi.yml
- filename: ci-hub-auth-api-openapi.yml
  format: yaml
  label: CI HUB Auth API
  slug: ci-hub-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ci-hub/openapi/ci-hub-auth-api-openapi.yml
- filename: ci-hub-system-api-openapi.yml
  format: yaml
  label: CI HUB System API
  slug: ci-hub-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ci-hub/openapi/ci-hub-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ci-hub.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
hosts:
- cert_expires: Jan 24 03:34:37 2027 GMT
  host: ci-hub.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: developer.ci-hub.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: mcp.ci-hub.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CI HUB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CI HUB, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: CI HUB
provider_slug: ci-hub
slug: ci-hub-domain-security
source_filename: ci-hub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ci-hub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 03:34:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.ci-hub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: false\n- host: mcp.ci-hub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ci-hub.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ci-hub/security/ci-hub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Digital Asset Management
- Content Management
- Product Information Management
- Integration
- Connectors
- Creative Tools
- Marketing
- Brand Management
- MCP
- Cloud Storage
- Germany
---
