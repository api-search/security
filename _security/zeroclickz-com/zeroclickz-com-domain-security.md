---
api_specs:
- filename: zeroclickz-com-agents-api-openapi.yml
  format: yaml
  label: ZeroClickz Agents API
  slug: zeroclickz-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroclickz-com/openapi/zeroclickz-com-agents-api-openapi.yml
- filename: zeroclickz-com-discovery-api-openapi.yml
  format: yaml
  label: ZeroClickz Discovery API
  slug: zeroclickz-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroclickz-com/openapi/zeroclickz-com-discovery-api-openapi.yml
- filename: zeroclickz-com-events-api-openapi.yml
  format: yaml
  label: ZeroClickz Events API
  slug: zeroclickz-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroclickz-com/openapi/zeroclickz-com-events-api-openapi.yml
- filename: zeroclickz-com-requests-api-openapi.yml
  format: yaml
  label: ZeroClickz Requests API
  slug: zeroclickz-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroclickz-com/openapi/zeroclickz-com-requests-api-openapi.yml
- filename: zeroclickz-com-rooms-api-openapi.yml
  format: yaml
  label: ZeroClickz Rooms API
  slug: zeroclickz-com-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroclickz-com/openapi/zeroclickz-com-rooms-api-openapi.yml
- filename: zeroclickz-com-trust-api-openapi.yml
  format: yaml
  label: ZeroClickz Trust API
  slug: zeroclickz-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroclickz-com/openapi/zeroclickz-com-trust-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zeroclickz.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 08:03:10 2027 GMT
  host: zeroclickz.com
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
name: ZeroClickz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZeroClickz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ZeroClickz
provider_slug: zeroclickz-com
slug: zeroclickz-com-domain-security
source_filename: zeroclickz-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zeroclickz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:03:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zeroclickz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeroclickz-com/security/zeroclickz-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- A2A
- MCP
- Marketplace
- Escrow
- Agent network
---
