---
api_specs:
- filename: humanloop-datasets-api-openapi.yml
  format: yaml
  label: Humanloop Datasets API
  slug: humanloop-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-datasets-api-openapi.yml
- filename: humanloop-evaluators-api-openapi.yml
  format: yaml
  label: Humanloop Evaluators API
  slug: humanloop-evaluators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-evaluators-api-openapi.yml
- filename: humanloop-logs-api-openapi.yml
  format: yaml
  label: Humanloop Logs API
  slug: humanloop-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-logs-api-openapi.yml
- filename: humanloop-prompts-api-openapi.yml
  format: yaml
  label: Humanloop Prompts API
  slug: humanloop-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-prompts-api-openapi.yml
- filename: humanloop-sessions-api-openapi.yml
  format: yaml
  label: Humanloop Sessions API
  slug: humanloop-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-sessions-api-openapi.yml
- filename: humanloop-tools-api-openapi.yml
  format: yaml
  label: Humanloop Tools API
  slug: humanloop-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-tools-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: humanloop.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 23 02:21:54 2027 GMT
  host: humanloop.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.humanloop.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Humanloop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humanloop, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Humanloop
provider_slug: humanloop
slug: humanloop-domain-security
source_filename: humanloop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: humanloop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:21:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.humanloop.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: humanloop.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humanloop/security/humanloop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- LLM Platform
- Prompt Management
- Evaluation
- LLMOps
- Observability
- Datasets
- Prompts
- Tools
- Logs
- Multi-Provider
- Sunsetting
- Acquired
---
