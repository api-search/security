---
api_specs:
- filename: miriel-documents-api-openapi.yml
  format: yaml
  label: Miriel Documents API
  slug: miriel-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miriel/openapi/miriel-documents-api-openapi.yml
- filename: miriel-learn-api-openapi.yml
  format: yaml
  label: Miriel Learn API
  slug: miriel-learn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miriel/openapi/miriel-learn-api-openapi.yml
- filename: miriel-monitoring-api-openapi.yml
  format: yaml
  label: Miriel Monitoring API
  slug: miriel-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miriel/openapi/miriel-monitoring-api-openapi.yml
- filename: miriel-policies-api-openapi.yml
  format: yaml
  label: Miriel Policies API
  slug: miriel-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miriel/openapi/miriel-policies-api-openapi.yml
- filename: miriel-projects-api-openapi.yml
  format: yaml
  label: Miriel Projects API
  slug: miriel-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miriel/openapi/miriel-projects-api-openapi.yml
- filename: miriel-query-api-openapi.yml
  format: yaml
  label: Miriel Query API
  slug: miriel-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miriel/openapi/miriel-query-api-openapi.yml
- filename: miriel-users-api-openapi.yml
  format: yaml
  label: Miriel Users API
  slug: miriel-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miriel/openapi/miriel-users-api-openapi.yml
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
  domain: miriel.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: miriel.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: api.prod.miriel.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Miriel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Miriel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Miriel
provider_slug: miriel
slug: miriel-domain-security
source_filename: miriel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: miriel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.prod.miriel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: miriel.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/miriel/security/miriel-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Context Engine
- Retrieval
- RAG
- Knowledge Graph
- Vector Search
- Agents
- LLM
- Developer Tools
---
