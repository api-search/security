---
api_specs:
- filename: pressa-dev-account-api-openapi.yml
  format: yaml
  label: Pressa Account API
  slug: pressa-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-account-api-openapi.yml
- filename: pressa-dev-compile-api-openapi.yml
  format: yaml
  label: Pressa Compile API
  slug: pressa-dev-compile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-compile-api-openapi.yml
- filename: pressa-dev-mcp-api-openapi.yml
  format: yaml
  label: Pressa MCP API
  slug: pressa-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-mcp-api-openapi.yml
- filename: pressa-dev-public-templates-api-openapi.yml
  format: yaml
  label: Pressa public templates API
  slug: pressa-dev-public-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-public-templates-api-openapi.yml
- filename: pressa-dev-render-api-openapi.yml
  format: yaml
  label: Pressa Render API
  slug: pressa-dev-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-render-api-openapi.yml
- filename: pressa-dev-templates-api-openapi.yml
  format: yaml
  label: Pressa Templates API
  slug: pressa-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-templates-api-openapi.yml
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
  domain: pressa.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 22:03:55 2027 GMT
  host: pressa.dev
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
- cert_expires: Feb 24 22:03:55 2027 GMT
  host: api.pressa.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pressa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pressa, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pressa
provider_slug: pressa-dev
slug: pressa-dev-domain-security
source_filename: pressa-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pressa.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 22:03:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pressa.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 22:03:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pressa.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pressa-dev/security/pressa-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Document Generation
- LaTeX
- PDF
- Software-as-a-Service
- Company
---
