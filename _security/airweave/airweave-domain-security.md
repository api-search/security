---
api_specs:
- filename: airweave-collections-api-openapi.yml
  format: yaml
  label: Airweave Collections API
  slug: airweave-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airweave/openapi/airweave-collections-api-openapi.yml
- filename: airweave-collections-search-api-openapi.yml
  format: yaml
  label: Airweave collections > search API
  slug: airweave-collections-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airweave/openapi/airweave-collections-search-api-openapi.yml
- filename: airweave-source-connections-api-openapi.yml
  format: yaml
  label: Airweave Source Connections API
  slug: airweave-source-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airweave/openapi/airweave-source-connections-api-openapi.yml
- filename: airweave-sources-api-openapi.yml
  format: yaml
  label: Airweave Sources API
  slug: airweave-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airweave/openapi/airweave-sources-api-openapi.yml
- filename: airweave-webhooks-api-openapi.yml
  format: yaml
  label: Airweave Webhooks API
  slug: airweave-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airweave/openapi/airweave-webhooks-api-openapi.yml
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
  domain: airweave.ai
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
- cert_expires: Feb 12 11:56:53 2027 GMT
  host: airweave.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 06:03:15 2027 GMT
  host: docs.airweave.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 09:19:22 2027 GMT
  host: api.airweave.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Airweave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airweave, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Airweave
provider_slug: airweave
slug: airweave-domain-security
source_filename: airweave-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: airweave.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:56:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.airweave.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 06:03:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.airweave.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:19:22 2027 GMT\n  hsts: null\ndomains:\n- domain: airweave.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airweave/security/airweave-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Search
- RAG
- Retrieval
- Agents
- MCP
- Vector Search
- Data Integration
- Context
---
