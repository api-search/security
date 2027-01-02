---
api_specs:
- filename: rettfrabonden-com-a2a-api-openapi.yml
  format: yaml
  label: Rett fra Bonden A2a API
  slug: rettfrabonden-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rettfrabonden-com/openapi/rettfrabonden-com-a2a-api-openapi.yml
- filename: rettfrabonden-com-marketplace-api-openapi.yml
  format: yaml
  label: Rett fra Bonden Marketplace API
  slug: rettfrabonden-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rettfrabonden-com/openapi/rettfrabonden-com-marketplace-api-openapi.yml
- filename: rettfrabonden-com-mcp-api-openapi.yml
  format: yaml
  label: Rett fra Bonden MCP API
  slug: rettfrabonden-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rettfrabonden-com/openapi/rettfrabonden-com-mcp-api-openapi.yml
- filename: rettfrabonden-com-stats-api-openapi.yml
  format: yaml
  label: Rett fra Bonden Stats API
  slug: rettfrabonden-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rettfrabonden-com/openapi/rettfrabonden-com-stats-api-openapi.yml
- filename: rettfrabonden-com-well-known-api-openapi.yml
  format: yaml
  label: Rett fra Bonden .well Known API
  slug: rettfrabonden-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rettfrabonden-com/openapi/rettfrabonden-com-well-known-api-openapi.yml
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
  domain: rettfrabonden.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 23:53:48 2027 GMT
  host: rettfrabonden.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rett fra Bonden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rett fra Bonden, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rett fra Bonden
provider_slug: rettfrabonden-com
slug: rettfrabonden-com-domain-security
source_filename: rettfrabonden-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rettfrabonden.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:53:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rettfrabonden.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rettfrabonden-com/security/rettfrabonden-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Local Food
- Agriculture
- Food
- Marketplace
- Directory
- Search
- Geolocation
- A2A
- MCP
- Norway
- Open Source
- Company
---
