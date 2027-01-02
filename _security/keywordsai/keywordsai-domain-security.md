---
api_specs:
- filename: keywordsai-datasets-api-openapi.yml
  format: yaml
  label: Keywords AI Datasets API
  slug: keywordsai-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keywordsai/openapi/keywordsai-datasets-api-openapi.yml
- filename: keywordsai-evaluators-api-openapi.yml
  format: yaml
  label: Keywords AI Evaluators API
  slug: keywordsai-evaluators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keywordsai/openapi/keywordsai-evaluators-api-openapi.yml
- filename: keywordsai-experiments-api-openapi.yml
  format: yaml
  label: Keywords AI Experiments API
  slug: keywordsai-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keywordsai/openapi/keywordsai-experiments-api-openapi.yml
- filename: keywordsai-gateway-api-openapi.yml
  format: yaml
  label: Keywords AI Gateway API
  slug: keywordsai-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keywordsai/openapi/keywordsai-gateway-api-openapi.yml
- filename: keywordsai-logging-api-openapi.yml
  format: yaml
  label: Keywords AI Logging API
  slug: keywordsai-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keywordsai/openapi/keywordsai-logging-api-openapi.yml
- filename: keywordsai-prompts-api-openapi.yml
  format: yaml
  label: Keywords AI Prompts API
  slug: keywordsai-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keywordsai/openapi/keywordsai-prompts-api-openapi.yml
- filename: keywordsai-threads-api-openapi.yml
  format: yaml
  label: Keywords AI Threads API
  slug: keywordsai-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keywordsai/openapi/keywordsai-threads-api-openapi.yml
- filename: keywordsai-traces-api-openapi.yml
  format: yaml
  label: Keywords AI Traces API
  slug: keywordsai-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keywordsai/openapi/keywordsai-traces-api-openapi.yml
- filename: keywordsai-users-api-openapi.yml
  format: yaml
  label: Keywords AI Users API
  slug: keywordsai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keywordsai/openapi/keywordsai-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: keywordsai.co
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 02:59:55 2027 GMT
  host: www.keywordsai.co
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
- cert_expires: Feb  9 02:59:55 2027 GMT
  host: docs.keywordsai.co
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
- cert_expires: Feb  9 02:59:55 2027 GMT
  host: api.keywordsai.co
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
name: Keywords AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keywords AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Keywords AI
provider_slug: keywordsai
slug: keywordsai-domain-security
source_filename: keywordsai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.keywordsai.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:59:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.keywordsai.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:59:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.keywordsai.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:59:55 2027 GMT\n  hsts: false\ndomains:\n- domain: keywordsai.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keywordsai/security/keywordsai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Observability
- Gateways
- Monitoring
- Real-Time
---
