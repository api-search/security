---
api_specs:
- filename: sourcebot-enterprise-ee-api-openapi.yml
  format: yaml
  label: Sourcebot Enterprise (EE) API
  slug: sourcebot-enterprise-ee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-enterprise-ee-api-openapi.yml
- filename: sourcebot-git-api-openapi.yml
  format: yaml
  label: Sourcebot Git API
  slug: sourcebot-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-git-api-openapi.yml
- filename: sourcebot-repositories-api-openapi.yml
  format: yaml
  label: Sourcebot Repositories API
  slug: sourcebot-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-repositories-api-openapi.yml
- filename: sourcebot-search-navigation-api-openapi.yml
  format: yaml
  label: Sourcebot Search & Navigation API
  slug: sourcebot-search-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-search-navigation-api-openapi.yml
- filename: sourcebot-system-api-openapi.yml
  format: yaml
  label: Sourcebot System API
  slug: sourcebot-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sourcebot.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 12:12:20 2027 GMT
  host: www.sourcebot.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 17:39:14 2027 GMT
  host: docs.sourcebot.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 17 23:59:59 2027 GMT
  host: app.sourcebot.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sourcebot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sourcebot, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sourcebot
provider_slug: sourcebot
slug: sourcebot-domain-security
source_filename: sourcebot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sourcebot.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:12:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sourcebot.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:39:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.sourcebot.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sourcebot.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sourcebot/security/sourcebot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Code Search
- Code Intelligence
- Developer Tools
- Source Code
- Version Control
- MCP
- AI Coding Agents
- Enterprise Search
- Self-Hosted
---
