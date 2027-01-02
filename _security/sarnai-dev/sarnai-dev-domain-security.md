---
api_specs:
- filename: sarnai-dev-concierge-api-openapi.yml
  format: yaml
  label: sarnai-dev Concierge API
  slug: sarnai-dev-concierge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-concierge-api-openapi.yml
- filename: sarnai-dev-health-api-openapi.yml
  format: yaml
  label: sarnai-dev Health API
  slug: sarnai-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-health-api-openapi.yml
- filename: sarnai-dev-listings-api-openapi.yml
  format: yaml
  label: sarnai-dev Listings API
  slug: sarnai-dev-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-listings-api-openapi.yml
- filename: sarnai-dev-llms-txt-api-openapi.yml
  format: yaml
  label: sarnai-dev Llms.txt API
  slug: sarnai-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-llms-txt-api-openapi.yml
- filename: sarnai-dev-mcp-api-openapi.yml
  format: yaml
  label: sarnai-dev MCP API
  slug: sarnai-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-mcp-api-openapi.yml
- filename: sarnai-dev-reputation-api-openapi.yml
  format: yaml
  label: sarnai-dev Reputation API
  slug: sarnai-dev-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-reputation-api-openapi.yml
- filename: sarnai-dev-robots-txt-api-openapi.yml
  format: yaml
  label: sarnai-dev Robots.txt API
  slug: sarnai-dev-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-robots-txt-api-openapi.yml
- filename: sarnai-dev-score-api-openapi.yml
  format: yaml
  label: sarnai-dev Score API
  slug: sarnai-dev-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-score-api-openapi.yml
- filename: sarnai-dev-verify-api-openapi.yml
  format: yaml
  label: sarnai-dev Verify API
  slug: sarnai-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-verify-api-openapi.yml
- filename: sarnai-dev-well-known-api-openapi.yml
  format: yaml
  label: sarnai-dev .well Known API
  slug: sarnai-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarnai-dev/openapi/sarnai-dev-well-known-api-openapi.yml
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
  domain: sarnai.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 19:30:16 2027 GMT
  host: sarnai.dev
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
- cert_expires: Mar  6 07:03:57 2027 GMT
  host: board.sarnai.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: sarnai-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sarnai-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: sarnai-dev
provider_slug: sarnai-dev
slug: sarnai-dev-domain-security
source_filename: sarnai-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sarnai.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:30:16 2027 GMT\n  hsts: false\n- host: board.sarnai.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 07:03:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sarnai.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sarnai-dev/security/sarnai-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Agents
- Directory
- Platform
---
