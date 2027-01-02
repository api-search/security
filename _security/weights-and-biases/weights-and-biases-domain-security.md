---
api_specs:
- filename: weights-and-biases-calls-api-openapi.yml
  format: yaml
  label: Weights & Biases Calls API
  slug: weights-and-biases-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weights-and-biases/openapi/weights-and-biases-calls-api-openapi.yml
- filename: weights-and-biases-costs-api-openapi.yml
  format: yaml
  label: Weights & Biases Costs API
  slug: weights-and-biases-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weights-and-biases/openapi/weights-and-biases-costs-api-openapi.yml
- filename: weights-and-biases-feedback-api-openapi.yml
  format: yaml
  label: Weights & Biases Feedback API
  slug: weights-and-biases-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weights-and-biases/openapi/weights-and-biases-feedback-api-openapi.yml
- filename: weights-and-biases-files-api-openapi.yml
  format: yaml
  label: Weights & Biases Files API
  slug: weights-and-biases-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weights-and-biases/openapi/weights-and-biases-files-api-openapi.yml
- filename: weights-and-biases-objects-api-openapi.yml
  format: yaml
  label: Weights & Biases Objects API
  slug: weights-and-biases-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weights-and-biases/openapi/weights-and-biases-objects-api-openapi.yml
- filename: weights-and-biases-refs-api-openapi.yml
  format: yaml
  label: Weights & Biases Refs API
  slug: weights-and-biases-refs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weights-and-biases/openapi/weights-and-biases-refs-api-openapi.yml
- filename: weights-and-biases-service-api-openapi.yml
  format: yaml
  label: Weights & Biases Service API
  slug: weights-and-biases-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weights-and-biases/openapi/weights-and-biases-service-api-openapi.yml
- filename: weights-and-biases-table-api-openapi.yml
  format: yaml
  label: Weights & Biases Table API
  slug: weights-and-biases-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weights-and-biases/openapi/weights-and-biases-table-api-openapi.yml
- filename: weights-and-biases-tables-api-openapi.yml
  format: yaml
  label: Weights & Biases Tables API
  slug: weights-and-biases-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weights-and-biases/openapi/weights-and-biases-tables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wandb.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
hosts:
- cert_expires: Feb 18 10:51:16 2027 GMT
  host: wandb.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 19:34:06 2027 GMT
  host: docs.wandb.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 00:15:14 2027 GMT
  host: api.wandb.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Weights & Biases Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weights & Biases, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Weights & Biases
provider_slug: weights-and-biases
slug: weights-and-biases-domain-security
source_filename: weights-and-biases-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wandb.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:51:16 2027 GMT\n  hsts: false\n- host: docs.wandb.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:34:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.wandb.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 00:15:14 2027 GMT\n  hsts: null\ndomains:\n- domain: wandb.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n \
  \ spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weights-and-biases/security/weights-and-biases-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Machine Learning
- MLOps
- Experiment Tracking
- Model Registry
- Generative AI
---
