---
api_specs:
- filename: uscodex-org-llms-txt-api-openapi.yml
  format: yaml
  label: US Codex Llms.txt API
  slug: uscodex-org-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-llms-txt-api-openapi.yml
- filename: uscodex-org-mcp-api-openapi.yml
  format: yaml
  label: US Codex MCP API
  slug: uscodex-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-mcp-api-openapi.yml
- filename: uscodex-org-search-api-openapi.yml
  format: yaml
  label: US Codex Search API
  slug: uscodex-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-search-api-openapi.yml
- filename: uscodex-org-up-api-openapi.yml
  format: yaml
  label: US Codex Up API
  slug: uscodex-org-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-up-api-openapi.yml
- filename: uscodex-org-usc-api-openapi.yml
  format: yaml
  label: US Codex Usc API
  slug: uscodex-org-usc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-usc-api-openapi.yml
- filename: uscodex-org-well-known-api-openapi.yml
  format: yaml
  label: US Codex .well Known API
  slug: uscodex-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uscodex-org/openapi/uscodex-org-well-known-api-openapi.yml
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
  domain: uscodex.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 19:04:36 2027 GMT
  host: uscodex.org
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
name: US Codex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Codex, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: US Codex
provider_slug: uscodex-org
slug: uscodex-org-domain-security
source_filename: uscodex-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uscodex.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 19:04:36 2027 GMT\n  hsts: false\ndomains:\n- domain: uscodex.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uscodex-org/security/uscodex-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Legal
- Data
- Government
- Open Data
---
