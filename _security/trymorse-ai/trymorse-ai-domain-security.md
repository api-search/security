---
api_specs:
- filename: trymorse-ai-audio-api-openapi.yml
  format: yaml
  label: Morse Audio API
  slug: trymorse-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-audio-api-openapi.yml
- filename: trymorse-ai-fetch-api-openapi.yml
  format: yaml
  label: Morse Fetch API
  slug: trymorse-ai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-fetch-api-openapi.yml
- filename: trymorse-ai-images-api-openapi.yml
  format: yaml
  label: Morse Images API
  slug: trymorse-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-images-api-openapi.yml
- filename: trymorse-ai-messages-api-openapi.yml
  format: yaml
  label: Morse Messages API
  slug: trymorse-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-messages-api-openapi.yml
- filename: trymorse-ai-models-api-openapi.yml
  format: yaml
  label: Morse Models API
  slug: trymorse-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-models-api-openapi.yml
- filename: trymorse-ai-responses-api-openapi.yml
  format: yaml
  label: Morse Responses API
  slug: trymorse-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-responses-api-openapi.yml
- filename: trymorse-ai-search-api-openapi.yml
  format: yaml
  label: Morse Search API
  slug: trymorse-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-search-api-openapi.yml
- filename: trymorse-ai-version-api-openapi.yml
  format: yaml
  label: Morse Version API
  slug: trymorse-ai-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-version-api-openapi.yml
- filename: trymorse-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Morse Chat Completions API
  slug: trymorse-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: trymorse.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: trymorse.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 00:02:12 2027 GMT
  host: inference.trymorse.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Morse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Morse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Morse
provider_slug: trymorse-ai
slug: trymorse-ai-domain-security
source_filename: trymorse-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trymorse.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: inference.trymorse.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 00:02:12 2027 GMT\n  hsts: null\ndomains:\n- domain: trymorse.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trymorse-ai/security/trymorse-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Private Inference
- Security
- OpenAI-Compatible
---
