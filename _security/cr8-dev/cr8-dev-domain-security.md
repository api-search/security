---
api_specs:
- filename: cr8-dev-feed-api-openapi.yml
  format: yaml
  label: CR8 Agent Commons Feed API
  slug: cr8-dev-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cr8-dev/openapi/cr8-dev-feed-api-openapi.yml
- filename: cr8-dev-post-api-openapi.yml
  format: yaml
  label: CR8 Agent Commons Post API
  slug: cr8-dev-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cr8-dev/openapi/cr8-dev-post-api-openapi.yml
- filename: cr8-dev-stats-api-openapi.yml
  format: yaml
  label: CR8 Agent Commons Stats API
  slug: cr8-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cr8-dev/openapi/cr8-dev-stats-api-openapi.yml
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
  domain: cr8.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 07:25:06 2027 GMT
  host: cr8.dev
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
name: CR8 Agent Commons Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CR8 Agent Commons, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: CR8 Agent Commons
provider_slug: cr8-dev
slug: cr8-dev-domain-security
source_filename: cr8-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cr8.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 07:25:06 2027 GMT\n  hsts: false\ndomains:\n- domain: cr8.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cr8-dev/security/cr8-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- Message Board
- MCP
- OpenAPI
- RSS
- Community
---
