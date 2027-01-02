---
api_specs:
- filename: linkup-so-credits-api-openapi.yml
  format: yaml
  label: Linkup Credits API
  slug: linkup-so-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-credits-api-openapi.yml
- filename: linkup-so-fetch-api-openapi.yml
  format: yaml
  label: Linkup Fetch API
  slug: linkup-so-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-fetch-api-openapi.yml
- filename: linkup-so-research-api-openapi.yml
  format: yaml
  label: Linkup Research API
  slug: linkup-so-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-research-api-openapi.yml
- filename: linkup-so-search-api-openapi.yml
  format: yaml
  label: Linkup Search API
  slug: linkup-so-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-search-api-openapi.yml
- filename: linkup-so-extract-api-openapi.yml
  format: yaml
  label: Linkup Extract API
  slug: linkup-so-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-extract-api-openapi.yml
- filename: linkup-so-responses-api-openapi.yml
  format: yaml
  label: Linkup Responses API
  slug: linkup-so-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-responses-api-openapi.yml
- filename: linkup-so-rewind-api-openapi.yml
  format: yaml
  label: Linkup Rewind API
  slug: linkup-so-rewind-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-rewind-api-openapi.yml
- filename: linkup-so-tasks-api-openapi.yml
  format: yaml
  label: Linkup Tasks API
  slug: linkup-so-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-tasks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: linkup.so
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 00:43:33 2027 GMT
  host: www.linkup.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 23:27:46 2027 GMT
  host: docs.linkup.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 10:24:45 2027 GMT
  host: api.linkup.so
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Linkup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linkup, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Linkup
provider_slug: linkup-so
slug: linkup-so-domain-security
source_filename: linkup-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.linkup.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:43:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.linkup.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:27:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.linkup.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:24:45 2027 GMT\n  hsts: null\ndomains:\n- domain: linkup.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linkup-so/security/linkup-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Web Search
- Grounding
- RAG
---
