---
api_specs:
- filename: uptrain-auth-api-openapi.yml
  format: yaml
  label: UpTrain Auth API
  slug: uptrain-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrain/openapi/uptrain-auth-api-openapi.yml
- filename: uptrain-checksets-api-openapi.yml
  format: yaml
  label: UpTrain Checksets API
  slug: uptrain-checksets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrain/openapi/uptrain-checksets-api-openapi.yml
- filename: uptrain-datasets-api-openapi.yml
  format: yaml
  label: UpTrain Datasets API
  slug: uptrain-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrain/openapi/uptrain-datasets-api-openapi.yml
- filename: uptrain-evaluation-api-openapi.yml
  format: yaml
  label: UpTrain Evaluation API
  slug: uptrain-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrain/openapi/uptrain-evaluation-api-openapi.yml
- filename: uptrain-root-cause-analysis-api-openapi.yml
  format: yaml
  label: UpTrain Root Cause Analysis API
  slug: uptrain-root-cause-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrain/openapi/uptrain-root-cause-analysis-api-openapi.yml
- filename: uptrain-runs-api-openapi.yml
  format: yaml
  label: UpTrain Runs API
  slug: uptrain-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrain/openapi/uptrain-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uptrain.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 27 11:47:41 2027 GMT
  host: uptrain.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 15:56:15 2027 GMT
  host: docs.uptrain.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: demo.uptrain.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UpTrain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UpTrain, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: UpTrain
provider_slug: uptrain
slug: uptrain-domain-security
source_filename: uptrain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uptrain.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:47:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.uptrain.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:56:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: demo.uptrain.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: uptrain.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uptrain/security/uptrain-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- LLM
- Evaluation
- LLM Evaluation
- Observability
- Open Source
---
