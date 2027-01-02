---
api_specs:
- filename: scorelook-fr-b2b-api-openapi.yml
  format: yaml
  label: ScoreLook B2B API
  slug: scorelook-fr-b2b-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorelook-fr/openapi/scorelook-fr-b2b-api-openapi.yml
- filename: scorelook-fr-distribution-api-openapi.yml
  format: yaml
  label: ScoreLook Distribution API
  slug: scorelook-fr-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorelook-fr/openapi/scorelook-fr-distribution-api-openapi.yml
- filename: scorelook-fr-legal-api-openapi.yml
  format: yaml
  label: ScoreLook Legal API
  slug: scorelook-fr-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorelook-fr/openapi/scorelook-fr-legal-api-openapi.yml
- filename: scorelook-fr-mcp-api-openapi.yml
  format: yaml
  label: ScoreLook MCP API
  slug: scorelook-fr-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorelook-fr/openapi/scorelook-fr-mcp-api-openapi.yml
- filename: scorelook-fr-proofs-api-openapi.yml
  format: yaml
  label: ScoreLook Proofs API
  slug: scorelook-fr-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorelook-fr/openapi/scorelook-fr-proofs-api-openapi.yml
- filename: scorelook-fr-shopping-api-openapi.yml
  format: yaml
  label: ScoreLook Shopping API
  slug: scorelook-fr-shopping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorelook-fr/openapi/scorelook-fr-shopping-api-openapi.yml
- filename: scorelook-fr-style-api-openapi.yml
  format: yaml
  label: ScoreLook Style API
  slug: scorelook-fr-style-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorelook-fr/openapi/scorelook-fr-style-api-openapi.yml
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
  domain: scorelook.fr
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 23:44:59 2027 GMT
  host: scorelook.fr
  hsts: true
  hsts_max_age: 31536000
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
name: ScoreLook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScoreLook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ScoreLook
provider_slug: scorelook-fr
slug: scorelook-fr-domain-security
source_filename: scorelook-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scorelook.fr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:44:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scorelook.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scorelook-fr/security/scorelook-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Fashion
- Artificial Intelligence
- Styling
- French
---
