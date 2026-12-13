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
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: baseten.co
  spf: true
hosts:
- cert_expires: Sep 11 13:15:58 2026 GMT
  host: www.baseten.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Aug 13 13:34:14 2026 GMT
  host: docs.baseten.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Sep 12 04:06:53 2026 GMT
  host: inference.baseten.co
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Baseten Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Baseten, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Baseten
provider_slug: baseten
slug: baseten-domain-security
source_filename: baseten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.baseten.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Sep 11 13:15:58 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.baseten.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Aug 13 13:34:14 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: inference.baseten.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Sep 12 04:06:53 2026 GMT\n  hsts: null\ndomains:\n- domain: baseten.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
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
