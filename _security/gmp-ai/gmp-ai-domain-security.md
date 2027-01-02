---
api_specs:
- filename: gmp-ai-action-api-openapi.yml
  format: yaml
  label: GMP.ai Action API
  slug: gmp-ai-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-action-api-openapi.yml
- filename: gmp-ai-ai-api-openapi.yml
  format: yaml
  label: GMP.ai AI API
  slug: gmp-ai-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-ai-api-openapi.yml
- filename: gmp-ai-default-api-openapi.yml
  format: yaml
  label: GMP.ai 대화 명령 API
  slug: gmp-ai-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-default-api-openapi.yml
- filename: gmp-ai-publish-api-openapi.yml
  format: yaml
  label: GMP.ai Publish API
  slug: gmp-ai-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-publish-api-openapi.yml
- filename: gmp-ai-write-api-openapi.yml
  format: yaml
  label: GMP.ai Write API
  slug: gmp-ai-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-write-api-openapi.yml
- filename: gmp-ai-read-api-openapi.yml
  format: yaml
  label: GMP.ai Read API
  slug: gmp-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-read-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gmp.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 03:16:24 2027 GMT
  host: gmp.ai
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
name: GMP.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GMP.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: GMP.ai
provider_slug: gmp-ai
slug: gmp-ai-domain-security
source_filename: gmp-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gmp.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:16:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gmp.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gmp-ai/security/gmp-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Advertising
- AI Search Optimization
- Content Marketing
- Data as a Service
- MCP
- South Korea
---
