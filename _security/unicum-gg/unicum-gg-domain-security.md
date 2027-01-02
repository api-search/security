---
api_specs:
- filename: unicum-gg-mcp-api-openapi.yml
  format: yaml
  label: unicum.gg MCP API
  slug: unicum-gg-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-mcp-api-openapi.yml
- filename: unicum-gg-og-images-api-openapi.yml
  format: yaml
  label: unicum.gg OG Images API
  slug: unicum-gg-og-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-og-images-api-openapi.yml
- filename: unicum-gg-server-api-openapi.yml
  format: yaml
  label: unicum.gg Server API
  slug: unicum-gg-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-server-api-openapi.yml
- filename: unicum-gg-streamers-api-openapi.yml
  format: yaml
  label: unicum.gg Streamers API
  slug: unicum-gg-streamers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-streamers-api-openapi.yml
- filename: unicum-gg-system-api-openapi.yml
  format: yaml
  label: unicum.gg System API
  slug: unicum-gg-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-system-api-openapi.yml
- filename: unicum-gg-tanks-api-openapi.yml
  format: yaml
  label: unicum.gg Tanks API
  slug: unicum-gg-tanks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-tanks-api-openapi.yml
- filename: unicum-gg-tournaments-api-openapi.yml
  format: yaml
  label: unicum.gg Tournaments API
  slug: unicum-gg-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-tournaments-api-openapi.yml
- filename: unicum-gg-clans-api-openapi.yml
  format: yaml
  label: unicum.gg Clans API
  slug: unicum-gg-clans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-clans-api-openapi.yml
- filename: unicum-gg-glossary-api-openapi.yml
  format: yaml
  label: unicum.gg Glossary API
  slug: unicum-gg-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-glossary-api-openapi.yml
- filename: unicum-gg-maps-api-openapi.yml
  format: yaml
  label: unicum.gg Maps API
  slug: unicum-gg-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-maps-api-openapi.yml
- filename: unicum-gg-players-api-openapi.yml
  format: yaml
  label: unicum.gg Players API
  slug: unicum-gg-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-players-api-openapi.yml
- filename: unicum-gg-calendar-api-openapi.yml
  format: yaml
  label: unicum.gg Calendar API
  slug: unicum-gg-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicum-gg/openapi/unicum-gg-calendar-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: '@'
    published: true
  dnssec: true
  dnssec_validated: true
  domain: unicum.gg
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 17:12:52 2027 GMT
  host: unicum.gg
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: unicum.gg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for unicum.gg, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: unicum.gg
provider_slug: unicum-gg
slug: unicum-gg-domain-security
source_filename: unicum-gg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unicum.gg\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 17:12:52 2027 GMT\n  hsts: null\ndomains:\n- domain: unicum.gg\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: '@'\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/unicum-gg/security/unicum-gg-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Gaming
- Stats
- World of Tanks
- Leaderboards
- MCP
---
