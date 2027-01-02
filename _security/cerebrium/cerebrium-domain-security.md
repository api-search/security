---
api_specs:
- filename: cerebrium-inference-api-openapi.yml
  format: yaml
  label: Cerebrium Inference API
  slug: cerebrium-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerebrium/openapi/cerebrium-inference-api-openapi.yml
- filename: cerebrium-openai-compatible-api-openapi.yml
  format: yaml
  label: Cerebrium OpenAI Compatible API
  slug: cerebrium-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerebrium/openapi/cerebrium-openai-compatible-api-openapi.yml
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
  domain: cerebrium.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Feb 22 17:38:42 2027 GMT
  host: www.cerebrium.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 15:05:53 2027 GMT
  host: status.cerebrium.ai
  hsts: true
  hsts_max_age: 63113904
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 13:32:55 2027 GMT
  host: api.aws.us-east-1.cerebrium.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cerebrium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cerebrium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cerebrium
provider_slug: cerebrium
slug: cerebrium-domain-security
source_filename: cerebrium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cerebrium.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 17:38:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: status.cerebrium.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 15:05:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63113904\n- host: api.aws.us-east-1.cerebrium.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:32:55 2027 GMT\n  hsts: null\ndomains:\n- domain: cerebrium.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/cerebrium/security/cerebrium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- GPU
- Serverless
- Inference
- ML Infrastructure
---
