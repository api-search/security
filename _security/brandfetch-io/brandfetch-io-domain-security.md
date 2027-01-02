---
api_specs:
- filename: brandfetch-io-agents-api-openapi.yml
  format: yaml
  label: Brandfetch Agents API
  slug: brandfetch-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-agents-api-openapi.yml
- filename: brandfetch-io-brands-api-openapi.yml
  format: yaml
  label: Brandfetch Brands API
  slug: brandfetch-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-brands-api-openapi.yml
- filename: brandfetch-io-context-api-openapi.yml
  format: yaml
  label: Brandfetch Context API
  slug: brandfetch-io-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-context-api-openapi.yml
- filename: brandfetch-io-search-api-openapi.yml
  format: yaml
  label: Brandfetch Search API
  slug: brandfetch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-search-api-openapi.yml
- filename: brandfetch-io-viewer-api-openapi.yml
  format: yaml
  label: Brandfetch Viewer API
  slug: brandfetch-io-viewer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-viewer-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: brandfetch.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 14 13:22:50 2027 GMT
  host: brandfetch.io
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
name: Brandfetch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brandfetch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Brandfetch
provider_slug: brandfetch-io
slug: brandfetch-io-domain-security
source_filename: brandfetch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brandfetch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:22:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: brandfetch.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brandfetch-io/security/brandfetch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Brand Data
- Logo
- Company Data
- Data Enrichment
- Transaction Enrichment
- MCP
- Agents
---
