---
api_specs:
- filename: promptlayer-evaluations-datasets-api-openapi.yml
  format: yaml
  label: PromptLayer Evaluations & Datasets API
  slug: promptlayer-evaluations-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptlayer/openapi/promptlayer-evaluations-datasets-api-openapi.yml
- filename: promptlayer-logging-tracking-api-openapi.yml
  format: yaml
  label: PromptLayer Logging & Tracking API
  slug: promptlayer-logging-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptlayer/openapi/promptlayer-logging-tracking-api-openapi.yml
- filename: promptlayer-prompt-registry-api-openapi.yml
  format: yaml
  label: PromptLayer Prompt Registry API
  slug: promptlayer-prompt-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptlayer/openapi/promptlayer-prompt-registry-api-openapi.yml
- filename: promptlayer-spans-traces-api-openapi.yml
  format: yaml
  label: PromptLayer Spans & Traces API
  slug: promptlayer-spans-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptlayer/openapi/promptlayer-spans-traces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: promptlayer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 01:35:06 2027 GMT
  host: www.promptlayer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 13:21:24 2027 GMT
  host: docs.promptlayer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 17:00:24 2027 GMT
  host: api.promptlayer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PromptLayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PromptLayer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: PromptLayer
provider_slug: promptlayer
slug: promptlayer-domain-security
source_filename: promptlayer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.promptlayer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 01:35:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.promptlayer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:21:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.promptlayer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 17:00:24 2027 GMT\n  hsts: null\ndomains:\n- domain: promptlayer.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promptlayer/security/promptlayer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- LLM
- Prompt Engineering
- Prompt Management
- Observability
- Evaluation
---
