---
api_specs:
- filename: meltwater-account-management-api-openapi.yml
  format: yaml
  label: Meltwater Account Management API
  slug: meltwater-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-account-management-api-openapi.yml
- filename: meltwater-bring-your-own-content-byoc-api-openapi.yml
  format: yaml
  label: Meltwater Bring Your Own Content (BYOC) API
  slug: meltwater-bring-your-own-content-byoc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-bring-your-own-content-byoc-api-openapi.yml
- filename: meltwater-explore-analytics-api-openapi.yml
  format: yaml
  label: Meltwater Explore+ Analytics API
  slug: meltwater-explore-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-explore-analytics-api-openapi.yml
- filename: meltwater-explore-assets-api-openapi.yml
  format: yaml
  label: Meltwater Explore+ Assets API
  slug: meltwater-explore-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-explore-assets-api-openapi.yml
- filename: meltwater-explore-search-api-openapi.yml
  format: yaml
  label: Meltwater Explore+ Search API
  slug: meltwater-explore-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-explore-search-api-openapi.yml
- filename: meltwater-listening-analytics-api-openapi.yml
  format: yaml
  label: Meltwater Listening Analytics API
  slug: meltwater-listening-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-listening-analytics-api-openapi.yml
- filename: meltwater-listening-exports-api-openapi.yml
  format: yaml
  label: Meltwater Listening Exports API
  slug: meltwater-listening-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-listening-exports-api-openapi.yml
- filename: meltwater-listening-search-api-openapi.yml
  format: yaml
  label: Meltwater Listening Search API
  slug: meltwater-listening-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-listening-search-api-openapi.yml
- filename: meltwater-listening-search-management-api-openapi.yml
  format: yaml
  label: Meltwater Listening Search Management API
  slug: meltwater-listening-search-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-listening-search-management-api-openapi.yml
- filename: meltwater-listening-streaming-api-openapi.yml
  format: yaml
  label: Meltwater Listening Streaming API
  slug: meltwater-listening-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-listening-streaming-api-openapi.yml
- filename: meltwater-mira-api-api-openapi.yml
  format: yaml
  label: Meltwater Mira API
  slug: meltwater-mira-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-mira-api-api-openapi.yml
- filename: meltwater-owned-analytics-api-openapi.yml
  format: yaml
  label: Meltwater Owned Analytics API
  slug: meltwater-owned-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-owned-analytics-api-openapi.yml
- filename: meltwater-analyze-api-openapi.yml
  format: yaml
  label: Meltwater Analyze API
  slug: meltwater-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-analyze-api-openapi.yml
- filename: meltwater-export-api-openapi.yml
  format: yaml
  label: Meltwater Export API
  slug: meltwater-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-export-api-openapi.yml
- filename: meltwater-llm-api-openapi.yml
  format: yaml
  label: Meltwater LLM API
  slug: meltwater-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meltwater/openapi/meltwater-llm-api-openapi.yml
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
  domain: meltwater.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Mar  4 04:31:15 2027 GMT
  host: www.meltwater.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 25 07:06:25 2027 GMT
  host: developer.meltwater.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 14:04:45 2027 GMT
  host: api.meltwater.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Meltwater Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meltwater, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Meltwater
provider_slug: meltwater
slug: meltwater-domain-security
source_filename: meltwater-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.meltwater.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 04:31:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.meltwater.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 07:06:25 2027 GMT\n  hsts: false\n- host: api.meltwater.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:04:45 2027 GMT\n  hsts: null\ndomains:\n- domain: meltwater.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/meltwater/security/meltwater-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Media Monitoring
- Social Listening
- PR Analytics
- Brand Intelligence
- News API
- Social Analytics
- Media Intelligence
---
