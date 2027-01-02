---
api_specs:
- filename: cuvo-co-a2a-api-openapi.yml
  format: yaml
  label: Cuvo Health A2a API
  slug: cuvo-co-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuvo-co/openapi/cuvo-co-a2a-api-openapi.yml
- filename: cuvo-co-acp-api-openapi.yml
  format: yaml
  label: Cuvo Health Acp API
  slug: cuvo-co-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuvo-co/openapi/cuvo-co-acp-api-openapi.yml
- filename: cuvo-co-content-api-openapi.yml
  format: yaml
  label: Cuvo Health Content API
  slug: cuvo-co-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuvo-co/openapi/cuvo-co-content-api-openapi.yml
- filename: cuvo-co-discovery-api-openapi.yml
  format: yaml
  label: Cuvo Health Discovery API
  slug: cuvo-co-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuvo-co/openapi/cuvo-co-discovery-api-openapi.yml
- filename: cuvo-co-mcp-api-openapi.yml
  format: yaml
  label: Cuvo Health MCP API
  slug: cuvo-co-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuvo-co/openapi/cuvo-co-mcp-api-openapi.yml
- filename: cuvo-co-status-api-openapi.yml
  format: yaml
  label: Cuvo Health Status API
  slug: cuvo-co-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuvo-co/openapi/cuvo-co-status-api-openapi.yml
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
  domain: cuvo.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - microsoft
  - slack
hosts:
- cert_expires: Feb 21 07:00:42 2027 GMT
  host: cuvo.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 15:21:49 2027 GMT
  host: developers.cuvo.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cuvo Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cuvo Health, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cuvo Health
provider_slug: cuvo-co
slug: cuvo-co-domain-security
source_filename: cuvo-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cuvo.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:00:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.cuvo.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 15:21:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cuvo.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cuvo-co/security/cuvo-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telehealth
- White‑Label Platform
- Pharmacy Fulfillment
- Brand Licensing
---
