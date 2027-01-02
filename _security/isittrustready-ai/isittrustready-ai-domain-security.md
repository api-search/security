---
api_specs:
- filename: isittrustready-ai-badge-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Badge API
  slug: isittrustready-ai-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-badge-api-openapi.yml
- filename: isittrustready-ai-jwk-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Jwk API
  slug: isittrustready-ai-jwk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-jwk-api-openapi.yml
- filename: isittrustready-ai-mcp-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready MCP API
  slug: isittrustready-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-mcp-api-openapi.yml
- filename: isittrustready-ai-og-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Og API
  slug: isittrustready-ai-og-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-og-api-openapi.yml
- filename: isittrustready-ai-r-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready R API
  slug: isittrustready-ai-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-r-api-openapi.yml
- filename: isittrustready-ai-rubric-json-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Rubric.json API
  slug: isittrustready-ai-rubric-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-rubric-json-api-openapi.yml
- filename: isittrustready-ai-scan-api-openapi.yml
  format: yaml
  label: Is It Trust-Ready Scan API
  slug: isittrustready-ai-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isittrustready-ai/openapi/isittrustready-ai-scan-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.isittrustready.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: isittrustready.ai
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 09:03:47 2027 GMT
  host: isittrustready.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 09:03:47 2027 GMT
  host: www.isittrustready.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 12:11:05 2027 GMT
  host: api.isittrustready.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Is It Trust-Ready Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Is It Trust-Ready, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Is It Trust-Ready
provider_slug: isittrustready-ai
slug: isittrustready-ai-domain-security
source_filename: isittrustready-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: isittrustready.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:03:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.isittrustready.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:03:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.isittrustready.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:11:05 2027 GMT\n  hsts: null\ndomains:\n- domain: isittrustready.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.isittrustready.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/isittrustready-ai/security/isittrustready-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Trust Score
- Agentic Web
- AI Agents
---
