---
api_specs:
- filename: theneo-import-api-openapi.yml
  format: yaml
  label: Theneo Import API
  slug: theneo-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theneo/openapi/theneo-import-api-openapi.yml
- filename: theneo-projects-api-openapi.yml
  format: yaml
  label: Theneo Projects API
  slug: theneo-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theneo/openapi/theneo-projects-api-openapi.yml
- filename: theneo-publishing-api-openapi.yml
  format: yaml
  label: Theneo Publishing API
  slug: theneo-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theneo/openapi/theneo-publishing-api-openapi.yml
- filename: theneo-users-api-openapi.yml
  format: yaml
  label: Theneo Users API
  slug: theneo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theneo/openapi/theneo-users-api-openapi.yml
- filename: theneo-workspaces-api-openapi.yml
  format: yaml
  label: Theneo Workspaces API
  slug: theneo-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theneo/openapi/theneo-workspaces-api-openapi.yml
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
  domain: theneo.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 10:26:26 2027 GMT
  host: www.theneo.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: api.theneo.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Theneo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Theneo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Theneo
provider_slug: theneo
slug: theneo-domain-security
source_filename: theneo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.theneo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:26:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.theneo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: theneo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theneo/security/theneo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Documentation
- Developer Portal
- Developer Tools
- Documentation Platform
- Artificial Intelligence
- AI Copilot
- MCP
- Platform
---
