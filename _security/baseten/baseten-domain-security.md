---
api_specs:
- filename: baseten-chat-completions-api-openapi.yml
  format: yaml
  label: Baseten Chat Completions API
  slug: baseten-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-chat-completions-api-openapi.yml
- filename: baseten-messages-api-openapi.yml
  format: yaml
  label: Baseten Messages API
  slug: baseten-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-messages-api-openapi.yml
- filename: baseten-async-request-api-openapi.yml
  format: yaml
  label: Baseten Async Request API
  slug: baseten-async-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-async-request-api-openapi.yml
- filename: baseten-non-regional-api-openapi.yml
  format: yaml
  label: Baseten Non Regional API
  slug: baseten-non-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-non-regional-api-openapi.yml
- filename: baseten-regional-api-openapi.yml
  format: yaml
  label: Baseten Regional API
  slug: baseten-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-regional-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 iodef "mailto:security@baseten.co"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: baseten.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Mar 14 07:48:48 2027 GMT
  host: www.baseten.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 02:22:33 2027 GMT
  host: docs.baseten.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 18:14:58 2027 GMT
  host: api.baseten.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Baseten Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Baseten, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Baseten
provider_slug: baseten
slug: baseten-domain-security
source_filename: baseten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.baseten.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 07:48:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.baseten.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 02:22:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.baseten.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 18:14:58 2027 GMT\n  hsts: null\ndomains:\n- domain: baseten.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:security@baseten.co\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n\
  \  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/baseten/security/baseten-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Machine Learning
- Inference
- Deployment
- MLOps
- OpenAI-Compatible
- Anthropic Compatible
- Truss
---
