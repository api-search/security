---
api_specs:
- filename: litehost-io-authentication-api-openapi.yml
  format: yaml
  label: Litehost Authentication API
  slug: litehost-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-authentication-api-openapi.yml
- filename: litehost-io-domains-api-openapi.yml
  format: yaml
  label: Litehost Domains API
  slug: litehost-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-domains-api-openapi.yml
- filename: litehost-io-projects-api-openapi.yml
  format: yaml
  label: Litehost Projects API
  slug: litehost-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-projects-api-openapi.yml
- filename: litehost-io-system-api-openapi.yml
  format: yaml
  label: Litehost System API
  slug: litehost-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-system-api-openapi.yml
- filename: litehost-io-user-api-openapi.yml
  format: yaml
  label: Litehost User API
  slug: litehost-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-user-api-openapi.yml
- filename: litehost-io-workspaces-api-openapi.yml
  format: yaml
  label: Litehost Workspaces API
  slug: litehost-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: litehost.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 23:48:20 2027 GMT
  host: litehost.io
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
name: Litehost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Litehost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Litehost
provider_slug: litehost-io
slug: litehost-io-domain-security
source_filename: litehost-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: litehost.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:48:20 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: litehost.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/litehost-io/security/litehost-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Hosting
- Static Sites
- File Sharing
- Link Sharing
- QR Codes
- MCP
- AI Agents
- Deployment
---
