---
api_specs:
- filename: openlayer-commits-api-openapi.yml
  format: yaml
  label: Openlayer Commits API
  slug: openlayer-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlayer/openapi/openlayer-commits-api-openapi.yml
- filename: openlayer-data-stream-api-openapi.yml
  format: yaml
  label: Openlayer Data Stream API
  slug: openlayer-data-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlayer/openapi/openlayer-data-stream-api-openapi.yml
- filename: openlayer-inference-pipelines-api-openapi.yml
  format: yaml
  label: Openlayer Inference Pipelines API
  slug: openlayer-inference-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlayer/openapi/openlayer-inference-pipelines-api-openapi.yml
- filename: openlayer-projects-api-openapi.yml
  format: yaml
  label: Openlayer Projects API
  slug: openlayer-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlayer/openapi/openlayer-projects-api-openapi.yml
- filename: openlayer-storage-api-openapi.yml
  format: yaml
  label: Openlayer Storage API
  slug: openlayer-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlayer/openapi/openlayer-storage-api-openapi.yml
- filename: openlayer-tests-api-openapi.yml
  format: yaml
  label: Openlayer Tests API
  slug: openlayer-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlayer/openapi/openlayer-tests-api-openapi.yml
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
  domain: openlayer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  9 04:17:49 2027 GMT
  host: www.openlayer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: api.openlayer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Openlayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Openlayer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Openlayer
provider_slug: openlayer
slug: openlayer-domain-security
source_filename: openlayer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openlayer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 04:17:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.openlayer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: openlayer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openlayer/security/openlayer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Evaluation
- Testing
- Observability
- LLM
- MLOps
---
