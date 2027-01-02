---
api_specs:
- filename: targetwise-ai-account-api-openapi.yml
  format: yaml
  label: targetwise-ai Account API
  slug: targetwise-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targetwise-ai/openapi/targetwise-ai-account-api-openapi.yml
- filename: targetwise-ai-autocomplete-api-openapi.yml
  format: yaml
  label: targetwise-ai Autocomplete API
  slug: targetwise-ai-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targetwise-ai/openapi/targetwise-ai-autocomplete-api-openapi.yml
- filename: targetwise-ai-companies-api-openapi.yml
  format: yaml
  label: targetwise-ai Companies API
  slug: targetwise-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targetwise-ai/openapi/targetwise-ai-companies-api-openapi.yml
- filename: targetwise-ai-employees-api-openapi.yml
  format: yaml
  label: targetwise-ai Employees API
  slug: targetwise-ai-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targetwise-ai/openapi/targetwise-ai-employees-api-openapi.yml
- filename: targetwise-ai-enrichment-api-openapi.yml
  format: yaml
  label: targetwise-ai Enrichment API
  slug: targetwise-ai-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targetwise-ai/openapi/targetwise-ai-enrichment-api-openapi.yml
- filename: targetwise-ai-prospecting-api-openapi.yml
  format: yaml
  label: targetwise-ai Prospecting API
  slug: targetwise-ai-prospecting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targetwise-ai/openapi/targetwise-ai-prospecting-api-openapi.yml
- filename: targetwise-ai-resolution-api-openapi.yml
  format: yaml
  label: targetwise-ai Resolution API
  slug: targetwise-ai-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targetwise-ai/openapi/targetwise-ai-resolution-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: targetwise.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 03:18:13 2027 GMT
  host: targetwise.ai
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
name: targetwise-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for targetwise-ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: targetwise-ai
provider_slug: targetwise-ai
slug: targetwise-ai-domain-security
source_filename: targetwise-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: targetwise.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 03:18:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: targetwise.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/targetwise-ai/security/targetwise-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Data Enrichment
- MCP
- Software-as-a-Service
---
