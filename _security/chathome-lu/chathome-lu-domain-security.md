---
api_specs:
- filename: chathome-lu-agent-api-openapi.yml
  format: yaml
  label: ChatHome Protected Agent API
  slug: protected-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chathome-lu/openapi/chathome-lu-agent-api-openapi.yml
- filename: chathome-lu-agents-api-openapi.yml
  format: yaml
  label: ChatHome Agents API
  slug: chathome-lu-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chathome-lu/openapi/chathome-lu-agents-api-openapi.yml
- filename: chathome-lu-listings-api-openapi.yml
  format: yaml
  label: ChatHome Listings API
  slug: chathome-lu-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chathome-lu/openapi/chathome-lu-listings-api-openapi.yml
- filename: chathome-lu-market-data-api-openapi.yml
  format: yaml
  label: ChatHome Market data API
  slug: chathome-lu-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chathome-lu/openapi/chathome-lu-market-data-api-openapi.yml
- filename: chathome-lu-search-api-openapi.yml
  format: yaml
  label: ChatHome Search API
  slug: chathome-lu-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chathome-lu/openapi/chathome-lu-search-api-openapi.yml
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
  domain: chathome.lu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 09:40:45 2027 GMT
  host: chathome.lu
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ChatHome Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChatHome, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ChatHome
provider_slug: chathome-lu
slug: chathome-lu-domain-security
source_filename: chathome-lu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chathome.lu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:40:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chathome.lu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chathome-lu/security/chathome-lu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Real Estate
- Property Search
- Luxembourg
- Housing
- Property Valuation
- AI Agents
- MCP
- A2A
---
