---
api_specs:
- filename: nous-research-models-api-openapi.yml
  format: yaml
  label: Nous Research Models API
  slug: nous-research-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nous-research/openapi/nous-research-models-api-openapi.yml
- filename: nous-research-chat-completions-api-openapi.yml
  format: yaml
  label: Nous Research Chat Completions API
  slug: nous-research-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nous-research/openapi/nous-research-chat-completions-api-openapi.yml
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
  domain: nousresearch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar  6 22:21:57 2027 GMT
  host: nousresearch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 16:43:34 2027 GMT
  host: portal.nousresearch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 00:54:39 2027 GMT
  host: inference-api.nousresearch.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nous Research Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nous Research, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nous Research
provider_slug: nous-research
slug: nous-research-domain-security
source_filename: nous-research-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nousresearch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 22:21:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: portal.nousresearch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:43:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: inference-api.nousresearch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:54:39 2027 GMT\n  hsts: false\ndomains:\n- domain: nousresearch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nous-research/security/nous-research-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- LLM
- Inference
- Agents
- Open Weights
- x402
- Foundation Models
---
