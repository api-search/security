---
api_specs:
- filename: requesty-api-keys-api-openapi.yml
  format: yaml
  label: Requesty API Keys API
  slug: requesty-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/requesty/openapi/requesty-api-keys-api-openapi.yml
- filename: requesty-embeddings-api-openapi.yml
  format: yaml
  label: Requesty Embeddings API
  slug: requesty-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/requesty/openapi/requesty-embeddings-api-openapi.yml
- filename: requesty-models-api-openapi.yml
  format: yaml
  label: Requesty Models API
  slug: requesty-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/requesty/openapi/requesty-models-api-openapi.yml
- filename: requesty-usage-api-openapi.yml
  format: yaml
  label: Requesty Usage API
  slug: requesty-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/requesty/openapi/requesty-usage-api-openapi.yml
- filename: requesty-chat-completions-api-openapi.yml
  format: yaml
  label: Requesty Chat Completions API
  slug: requesty-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/requesty/openapi/requesty-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: requesty.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 26 09:40:15 2027 GMT
  host: www.requesty.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 15:58:06 2027 GMT
  host: docs.requesty.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: router.requesty.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Requesty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Requesty, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Requesty
provider_slug: requesty
slug: requesty-domain-security
source_filename: requesty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.requesty.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:40:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.requesty.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 15:58:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: router.requesty.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: requesty.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/requesty/security/requesty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- LLM
- Routing
- Gateways
- Observability
- Real-Time
- A2A
---
