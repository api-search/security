---
api_specs:
- filename: prisminference-com-anthropic-api-openapi.yml
  format: yaml
  label: Prism Anthropic API
  slug: prisminference-com-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-anthropic-api-openapi.yml
- filename: prisminference-com-health-api-openapi.yml
  format: yaml
  label: Prism Health API
  slug: prisminference-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-health-api-openapi.yml
- filename: prisminference-com-models-api-openapi.yml
  format: yaml
  label: Prism Models API
  slug: prisminference-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-models-api-openapi.yml
- filename: prisminference-com-openai-api-openapi.yml
  format: yaml
  label: Prism Open AI API
  slug: prisminference-com-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-openai-api-openapi.yml
- filename: prisminference-com-prism-inference-api-api-openapi.yml
  format: yaml
  label: Prism Prism Inference API
  slug: prisminference-com-prism-inference-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-prism-inference-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prisminference.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 18:53:48 2027 GMT
  host: prisminference.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prism Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prism, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prism
provider_slug: prisminference-com
slug: prisminference-com-domain-security
source_filename: prisminference-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prisminference.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:53:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: prisminference.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prisminference-com/security/prisminference-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- Open-Weight Models
- OpenAI-Compatible
- Anthropic Compatible
- Coding Agents
- Zero Data Retention
---
