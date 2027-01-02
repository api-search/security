---
api_specs:
- filename: statshawk-ai-account-api-openapi.yml
  format: yaml
  label: Statshawk Account API
  slug: statshawk-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-account-api-openapi.yml
- filename: statshawk-ai-analysis-api-openapi.yml
  format: yaml
  label: Statshawk Analysis API
  slug: statshawk-ai-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-analysis-api-openapi.yml
- filename: statshawk-ai-assets-api-openapi.yml
  format: yaml
  label: Statshawk Assets API
  slug: statshawk-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-assets-api-openapi.yml
- filename: statshawk-ai-competitions-api-openapi.yml
  format: yaml
  label: Statshawk Competitions API
  slug: statshawk-ai-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-competitions-api-openapi.yml
- filename: statshawk-ai-contests-api-openapi.yml
  format: yaml
  label: Statshawk Contests API
  slug: statshawk-ai-contests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-contests-api-openapi.yml
- filename: statshawk-ai-persons-api-openapi.yml
  format: yaml
  label: Statshawk Persons API
  slug: statshawk-ai-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-persons-api-openapi.yml
- filename: statshawk-ai-teams-api-openapi.yml
  format: yaml
  label: Statshawk Teams API
  slug: statshawk-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-teams-api-openapi.yml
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
  domain: statshawk.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 21:36:40 2027 GMT
  host: www.statshawk.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 18:57:59 2027 GMT
  host: api.statshawk.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Statshawk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statshawk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Statshawk
provider_slug: statshawk-ai
slug: statshawk-ai-domain-security
source_filename: statshawk-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.statshawk.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:36:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.statshawk.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 18:57:59 2027 GMT\n  hsts: false\ndomains:\n- domain: statshawk.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statshawk-ai/security/statshawk-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Statistics
- MCP
- Artificial Intelligence
---
