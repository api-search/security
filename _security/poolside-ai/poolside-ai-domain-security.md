---
api_specs:
- filename: poolside-ai-chat-api-openapi.yml
  format: yaml
  label: Poolside Chat API
  slug: poolside-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poolside-ai/openapi/poolside-ai-chat-api-openapi.yml
- filename: poolside-ai-models-api-openapi.yml
  format: yaml
  label: Poolside Models API
  slug: poolside-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poolside-ai/openapi/poolside-ai-models-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: poolside.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Mar 16 00:01:30 2027 GMT
  host: poolside.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 15:11:23 2027 GMT
  host: docs.poolside.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Poolside Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Poolside, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Poolside
provider_slug: poolside-ai
slug: poolside-ai-domain-security
source_filename: poolside-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: poolside.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 00:01:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.poolside.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:11:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: poolside.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/poolside-ai/security/poolside-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Foundation Models
- Agentic Coding
- Software Engineering
- Enterprise
- On-Prem
- Open Weights
---
