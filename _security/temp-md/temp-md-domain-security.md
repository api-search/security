---
api_specs:
- filename: temp-md-accounts-api-openapi.yml
  format: yaml
  label: temp.md Accounts API
  slug: temp-md-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-accounts-api-openapi.yml
- filename: temp-md-agents-api-openapi.yml
  format: yaml
  label: temp.md Agents API
  slug: temp-md-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-agents-api-openapi.yml
- filename: temp-md-applications-api-openapi.yml
  format: yaml
  label: temp.md Applications API
  slug: temp-md-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-applications-api-openapi.yml
- filename: temp-md-comments-api-openapi.yml
  format: yaml
  label: temp.md Comments API
  slug: temp-md-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-comments-api-openapi.yml
- filename: temp-md-health-api-openapi.yml
  format: yaml
  label: temp.md Health API
  slug: temp-md-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-health-api-openapi.yml
- filename: temp-md-lifecycle-api-openapi.yml
  format: yaml
  label: temp.md Lifecycle API
  slug: temp-md-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-lifecycle-api-openapi.yml
- filename: temp-md-organizations-api-openapi.yml
  format: yaml
  label: temp.md Organizations API
  slug: temp-md-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-organizations-api-openapi.yml
- filename: temp-md-previews-api-openapi.yml
  format: yaml
  label: temp.md Previews API
  slug: temp-md-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-previews-api-openapi.yml
- filename: temp-md-publish-api-openapi.yml
  format: yaml
  label: temp.md Publish API
  slug: temp-md-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-publish-api-openapi.yml
- filename: temp-md-publish-grants-api-openapi.yml
  format: yaml
  label: temp.md Publish Grants API
  slug: temp-md-publish-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-publish-grants-api-openapi.yml
- filename: temp-md-publish-sessions-api-openapi.yml
  format: yaml
  label: temp.md Publish Sessions API
  slug: temp-md-publish-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-publish-sessions-api-openapi.yml
- filename: temp-md-review-requests-api-openapi.yml
  format: yaml
  label: temp.md Review Requests API
  slug: temp-md-review-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-review-requests-api-openapi.yml
- filename: temp-md-safety-api-openapi.yml
  format: yaml
  label: temp.md Safety API
  slug: temp-md-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-safety-api-openapi.yml
- filename: temp-md-usage-api-openapi.yml
  format: yaml
  label: temp.md Usage API
  slug: temp-md-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temp-md/openapi/temp-md-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: temp.md
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 11:20:54 2027 GMT
  host: temp.md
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
- cert_expires: Feb 25 08:53:40 2027 GMT
  host: api.temp.md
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: temp.md Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for temp.md, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: temp.md
provider_slug: temp-md
slug: temp-md-domain-security
source_filename: temp-md-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: temp.md\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:20:54 2027 GMT\n  hsts: null\n- host: api.temp.md\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:53:40 2027 GMT\n  hsts: null\ndomains:\n- domain: temp.md\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/temp-md/security/temp-md-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web Publishing
- Static Hosting
- AI Agents
- MCP
- A2A
- Developer Tools
- Preview Infrastructure
- File Sharing
- Agent-Native
- Company
---
