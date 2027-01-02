---
api_specs:
- filename: vectorshift-actions-api-openapi.yml
  format: yaml
  label: VectorShift Actions API
  slug: vectorshift-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-actions-api-openapi.yml
- filename: vectorshift-changes-api-openapi.yml
  format: yaml
  label: VectorShift Changes API
  slug: vectorshift-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-changes-api-openapi.yml
- filename: vectorshift-chatbot-api-openapi.yml
  format: yaml
  label: VectorShift Chatbot API
  slug: vectorshift-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-chatbot-api-openapi.yml
- filename: vectorshift-chatbots-api-openapi.yml
  format: yaml
  label: VectorShift Chatbots API
  slug: vectorshift-chatbots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-chatbots-api-openapi.yml
- filename: vectorshift-decisions-api-openapi.yml
  format: yaml
  label: VectorShift Decisions API
  slug: vectorshift-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-decisions-api-openapi.yml
- filename: vectorshift-facts-and-figures-api-openapi.yml
  format: yaml
  label: VectorShift facts and figures API
  slug: vectorshift-facts-and-figures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-facts-and-figures-api-openapi.yml
- filename: vectorshift-imports-api-openapi.yml
  format: yaml
  label: VectorShift Imports API
  slug: vectorshift-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-imports-api-openapi.yml
- filename: vectorshift-knowledge-base-api-openapi.yml
  format: yaml
  label: VectorShift Knowledge Base API
  slug: vectorshift-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-knowledge-base-api-openapi.yml
- filename: vectorshift-model-api-openapi.yml
  format: yaml
  label: VectorShift Model API
  slug: vectorshift-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-model-api-openapi.yml
- filename: vectorshift-pipeline-api-openapi.yml
  format: yaml
  label: VectorShift Pipeline API
  slug: vectorshift-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-pipeline-api-openapi.yml
- filename: vectorshift-pipelines-api-openapi.yml
  format: yaml
  label: VectorShift Pipelines API
  slug: vectorshift-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-pipelines-api-openapi.yml
- filename: vectorshift-record-search-api-openapi.yml
  format: yaml
  label: VectorShift Record Search API
  slug: vectorshift-record-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-record-search-api-openapi.yml
- filename: vectorshift-record-write-jobs-api-openapi.yml
  format: yaml
  label: VectorShift Record Write Jobs API
  slug: vectorshift-record-write-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-record-write-jobs-api-openapi.yml
- filename: vectorshift-records-api-openapi.yml
  format: yaml
  label: VectorShift Records API
  slug: vectorshift-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-records-api-openapi.yml
- filename: vectorshift-scenarios-api-openapi.yml
  format: yaml
  label: VectorShift Scenarios API
  slug: vectorshift-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-scenarios-api-openapi.yml
- filename: vectorshift-schema-api-openapi.yml
  format: yaml
  label: VectorShift Schema API
  slug: vectorshift-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-schema-api-openapi.yml
- filename: vectorshift-transformation-api-openapi.yml
  format: yaml
  label: VectorShift Transformation API
  slug: vectorshift-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-transformation-api-openapi.yml
- filename: vectorshift-transformations-api-openapi.yml
  format: yaml
  label: VectorShift Transformations API
  slug: vectorshift-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-transformations-api-openapi.yml
- filename: vectorshift-users-api-openapi.yml
  format: yaml
  label: VectorShift Users API
  slug: vectorshift-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vectorshift.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - zoom
hosts:
- cert_expires: May 11 23:59:59 2027 GMT
  host: www.vectorshift.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VectorShift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VectorShift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: VectorShift
provider_slug: vectorshift
slug: vectorshift-domain-security
source_filename: vectorshift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vectorshift.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: vectorshift.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vectorshift/security/vectorshift-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Generative AI
- No-Code
- Pipelines
- Knowledge Bases
- RAG
- Workflow Automation
- Chatbots
---
