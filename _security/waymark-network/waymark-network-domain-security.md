---
api_specs:
- filename: waymark-network-contributors-json-api-openapi.yml
  format: yaml
  label: Waymark Contributors.json API
  slug: waymark-network-contributors-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-contributors-json-api-openapi.yml
- filename: waymark-network-drift-alerts-api-openapi.yml
  format: yaml
  label: Waymark Drift Alerts API
  slug: waymark-network-drift-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-drift-alerts-api-openapi.yml
- filename: waymark-network-drift-json-api-openapi.yml
  format: yaml
  label: Waymark Drift.json API
  slug: waymark-network-drift-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-drift-json-api-openapi.yml
- filename: waymark-network-freshness-api-openapi.yml
  format: yaml
  label: Waymark Freshness API
  slug: waymark-network-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-freshness-api-openapi.yml
- filename: waymark-network-keys-api-openapi.yml
  format: yaml
  label: Waymark Keys API
  slug: waymark-network-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-keys-api-openapi.yml
- filename: waymark-network-r-api-openapi.yml
  format: yaml
  label: Waymark R API
  slug: waymark-network-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-r-api-openapi.yml
- filename: waymark-network-search-api-openapi.yml
  format: yaml
  label: Waymark Search API
  slug: waymark-network-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-search-api-openapi.yml
- filename: waymark-network-stats-api-openapi.yml
  format: yaml
  label: Waymark Stats API
  slug: waymark-network-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-stats-api-openapi.yml
- filename: waymark-network-usage-api-openapi.yml
  format: yaml
  label: Waymark Usage API
  slug: waymark-network-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-usage-api-openapi.yml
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
  domain: waymark.network
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 21:50:45 2027 GMT
  host: waymark.network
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
- cert_expires: Mar  5 16:08:04 2027 GMT
  host: mcp.waymark.network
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Waymark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Waymark, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Waymark
provider_slug: waymark-network
slug: waymark-network-domain-security
source_filename: waymark-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: waymark.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:50:45 2027 GMT\n  hsts: false\n- host: mcp.waymark.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:08:04 2027 GMT\n  hsts: false\ndomains:\n- domain: waymark.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/waymark-network/security/waymark-network-domain-security.yml
summary_line: TLSv1.3
tags:
- AI Agents
- Procedural knowledge
- Developer Tools
- Integration
---
