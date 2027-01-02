---
api_specs:
- filename: adaption-datasets-api-openapi.yml
  format: yaml
  label: Adaption Datasets API
  slug: adaption-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-datasets-api-openapi.yml
- filename: adaption-autoscientist-api-openapi.yml
  format: yaml
  label: Adaption Autoscientist API
  slug: adaption-autoscientist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-autoscientist-api-openapi.yml
- filename: adaption-dataset-api-openapi.yml
  format: yaml
  label: Adaption Dataset API
  slug: adaption-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-dataset-api-openapi.yml
- filename: adaption-invent-api-openapi.yml
  format: yaml
  label: Adaption Invent API
  slug: adaption-invent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-invent-api-openapi.yml
- filename: adaption-leaderboard-api-openapi.yml
  format: yaml
  label: Adaption Leaderboard API
  slug: adaption-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-leaderboard-api-openapi.yml
- filename: adaption-models-api-openapi.yml
  format: yaml
  label: Adaption Models API
  slug: adaption-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-models-api-openapi.yml
- filename: adaption-responses-api-openapi.yml
  format: yaml
  label: Adaption Responses API
  slug: adaption-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-responses-api-openapi.yml
- filename: adaption-stacks-api-openapi.yml
  format: yaml
  label: Adaption Stacks API
  slug: adaption-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-stacks-api-openapi.yml
- filename: adaption-tools-api-openapi.yml
  format: yaml
  label: Adaption Tools API
  slug: adaption-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-tools-api-openapi.yml
- filename: adaption-training-models-api-openapi.yml
  format: yaml
  label: Adaption Training Models API
  slug: adaption-training-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-training-models-api-openapi.yml
- filename: adaption-chat-completions-api-openapi.yml
  format: yaml
  label: Adaption Chat Completions API
  slug: adaption-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaption/openapi/adaption-chat-completions-api-openapi.yml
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
  domain: adaptionlabs.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 15 14:37:03 2027 GMT
  host: www.adaptionlabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 18:46:14 2027 GMT
  host: docs.adaptionlabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 11 23:59:59 2027 GMT
  host: api.prod.adaptionlabs.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adaption Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adaption, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Adaption
provider_slug: adaption
slug: adaption-domain-security
source_filename: adaption-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adaptionlabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:37:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.adaptionlabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:46:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prod.adaptionlabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: adaptionlabs.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/adaption/security/adaption-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Training Data
- Datasets
- Data Augmentation
- LLM
- Model Training
- Developer Tools
---
