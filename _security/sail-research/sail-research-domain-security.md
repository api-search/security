---
api_specs:
- filename: sail-research-batches-api-api-openapi.yml
  format: yaml
  label: Sail Research Batches API
  slug: sail-research-batches-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-batches-api-api-openapi.yml
- filename: sail-research-chat-completions-api-api-openapi.yml
  format: yaml
  label: Sail Research Chat Completions API
  slug: sail-research-chat-completions-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-chat-completions-api-api-openapi.yml
- filename: sail-research-messages-api-api-openapi.yml
  format: yaml
  label: Sail Research Messages API
  slug: sail-research-messages-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-messages-api-api-openapi.yml
- filename: sail-research-models-api-api-openapi.yml
  format: yaml
  label: Sail Research Models API
  slug: sail-research-models-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-models-api-api-openapi.yml
- filename: sail-research-responses-api-api-openapi.yml
  format: yaml
  label: Sail Research Responses API
  slug: sail-research-responses-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-responses-api-api-openapi.yml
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
  domain: sailresearch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 27 08:55:13 2027 GMT
  host: www.sailresearch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 02:11:41 2027 GMT
  host: docs.sailresearch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: api.sailresearch.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sail Research Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sail Research, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sail Research
provider_slug: sail-research
slug: sail-research-domain-security
source_filename: sail-research-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sailresearch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:55:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sailresearch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 02:11:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sailresearch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sailresearch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sail-research/security/sail-research-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- LLM
- Inference
- Agents
- Machine Learning
- Developer Tools
- Open Source Models
- Infrastructure
---
