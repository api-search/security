---
api_specs:
- filename: gentrace-datasets-api-openapi.yml
  format: yaml
  label: Gentrace Datasets API
  slug: gentrace-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentrace/openapi/gentrace-datasets-api-openapi.yml
- filename: gentrace-experiments-api-openapi.yml
  format: yaml
  label: Gentrace Experiments API
  slug: gentrace-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentrace/openapi/gentrace-experiments-api-openapi.yml
- filename: gentrace-pipelines-api-openapi.yml
  format: yaml
  label: Gentrace Pipelines API
  slug: gentrace-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentrace/openapi/gentrace-pipelines-api-openapi.yml
- filename: gentrace-test-cases-api-openapi.yml
  format: yaml
  label: Gentrace Test Cases API
  slug: gentrace-test-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentrace/openapi/gentrace-test-cases-api-openapi.yml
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
  domain: gentrace.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 05:27:39 2027 GMT
  host: gentrace.ai
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gentrace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gentrace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gentrace
provider_slug: gentrace
slug: gentrace-domain-security
source_filename: gentrace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gentrace.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 05:27:39 2027 GMT\n  hsts: false\ndomains:\n- domain: gentrace.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gentrace/security/gentrace-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- LLM
- Evaluation
- Testing
- Observability
- Machine Learning
- Developer Tools
- Defunct
---
