---
api_specs:
- filename: infini-ai-openapi-generated.yml
  format: yaml
  label: Infini-AI (无问芯穹) API
  slug: infini-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infini-ai/openapi/_ae-authored/infini-ai-openapi-generated.yml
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
  domain: infini-ai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  9 23:01:34 2027 GMT
  host: docs.infini-ai.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 26 23:02:58 2027 GMT
  host: cloud.infini-ai.com
  hsts: true
  hsts_max_age: 315536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Infini-AI (无问芯穹) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infini-AI (无问芯穹), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Infini-AI (无问芯穹)
provider_slug: infini-ai
slug: infini-ai-domain-security
source_filename: infini-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.infini-ai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  9 23:01:34 2027 GMT\n  hsts: null\n- host: cloud.infini-ai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:02:58 2027 GMT\n  hsts: true\n  hsts_max_age: 315536000\ndomains:\n- domain: infini-ai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infini-ai/security/infini-ai-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- LLM
- Model as a Service
- Inference
- ComfyUI
- Agents
- AGI Compute
- OpenAI-Compatible
---
