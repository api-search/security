---
api_specs:
- filename: blitz-api-ai-account-api-openapi.yml
  format: yaml
  label: blitz-api-ai Account API
  slug: blitz-api-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-account-api-openapi.yml
- filename: blitz-api-ai-changelog-api-openapi.yml
  format: yaml
  label: blitz-api-ai Changelog API
  slug: blitz-api-ai-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-changelog-api-openapi.yml
- filename: blitz-api-ai-company-api-openapi.yml
  format: yaml
  label: blitz-api-ai Company API
  slug: blitz-api-ai-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-company-api-openapi.yml
- filename: blitz-api-ai-company-enrichment-api-openapi.yml
  format: yaml
  label: blitz-api-ai Company Enrichment API
  slug: blitz-api-ai-company-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-company-enrichment-api-openapi.yml
- filename: blitz-api-ai-company-search-api-openapi.yml
  format: yaml
  label: blitz-api-ai Company Search API
  slug: blitz-api-ai-company-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-company-search-api-openapi.yml
- filename: blitz-api-ai-enrichment-api-openapi.yml
  format: yaml
  label: blitz-api-ai Enrichment API
  slug: blitz-api-ai-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-enrichment-api-openapi.yml
- filename: blitz-api-ai-job-search-api-openapi.yml
  format: yaml
  label: blitz-api-ai Job Search API
  slug: blitz-api-ai-job-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-job-search-api-openapi.yml
- filename: blitz-api-ai-jobs-api-openapi.yml
  format: yaml
  label: blitz-api-ai Jobs API
  slug: blitz-api-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-jobs-api-openapi.yml
- filename: blitz-api-ai-people-enrichment-api-openapi.yml
  format: yaml
  label: blitz-api-ai People Enrichment API
  slug: blitz-api-ai-people-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-people-enrichment-api-openapi.yml
- filename: blitz-api-ai-people-search-api-openapi.yml
  format: yaml
  label: blitz-api-ai People Search API
  slug: blitz-api-ai-people-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-people-search-api-openapi.yml
- filename: blitz-api-ai-search-api-openapi.yml
  format: yaml
  label: blitz-api-ai Search API
  slug: blitz-api-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-search-api-openapi.yml
- filename: blitz-api-ai-utilities-api-openapi.yml
  format: yaml
  label: blitz-api-ai Utilities API
  slug: blitz-api-ai-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-utilities-api-openapi.yml
- filename: blitz-api-ai-zeroclick-api-openapi.yml
  format: yaml
  label: blitz-api-ai Zeroclick API
  slug: blitz-api-ai-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blitz-api-ai/openapi/blitz-api-ai-zeroclick-api-openapi.yml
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
  domain: blitz-api.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 03:02:54 2027 GMT
  host: blitz-api.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 08:03:25 2027 GMT
  host: docs.blitz-api.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 18:11:48 2027 GMT
  host: agents.blitz-api.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: blitz-api-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for blitz-api-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: blitz-api-ai
provider_slug: blitz-api-ai
slug: blitz-api-ai-domain-security
source_filename: blitz-api-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blitz-api.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:02:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.blitz-api.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:03:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: agents.blitz-api.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:11:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blitz-api.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blitz-api-ai/security/blitz-api-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Data
- Data Enrichment
- Go-To-Market
---
