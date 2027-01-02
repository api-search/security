---
api_specs:
- filename: reprompt-attributes-api-openapi.yml
  format: yaml
  label: Reprompt Attributes API
  slug: reprompt-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-attributes-api-openapi.yml
- filename: reprompt-batches-api-openapi.yml
  format: yaml
  label: Reprompt Batches API
  slug: reprompt-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-batches-api-openapi.yml
- filename: reprompt-enrichments-api-openapi.yml
  format: yaml
  label: Reprompt Enrichments API
  slug: reprompt-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-enrichments-api-openapi.yml
- filename: reprompt-exports-api-openapi.yml
  format: yaml
  label: Reprompt Exports API
  slug: reprompt-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-exports-api-openapi.yml
- filename: reprompt-jobs-api-openapi.yml
  format: yaml
  label: Reprompt Jobs API
  slug: reprompt-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-jobs-api-openapi.yml
- filename: reprompt-place-enrichment-api-openapi.yml
  format: yaml
  label: Reprompt Place Enrichment API
  slug: reprompt-place-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-place-enrichment-api-openapi.yml
- filename: reprompt-search-answers-api-openapi.yml
  format: yaml
  label: Reprompt Search & Answers API
  slug: reprompt-search-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-search-answers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: repromptai.com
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
- cert_expires: Feb 16 22:49:19 2027 GMT
  host: repromptai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reprompt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reprompt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Reprompt
provider_slug: reprompt
slug: reprompt-domain-security
source_filename: reprompt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: repromptai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 22:49:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: repromptai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reprompt/security/reprompt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Place Data
- Data Enrichment
- Business Data
- Location Data
- KYB
- Web Search
- AI Agents
- Geospatial
---
