---
api_specs:
- filename: kymaapi-com-audio-api-openapi.yml
  format: yaml
  label: kymaapi-com Audio API
  slug: kymaapi-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-audio-api-openapi.yml
- filename: kymaapi-com-auth-api-openapi.yml
  format: yaml
  label: kymaapi-com Auth API
  slug: kymaapi-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-auth-api-openapi.yml
- filename: kymaapi-com-chat-api-openapi.yml
  format: yaml
  label: kymaapi-com Chat API
  slug: kymaapi-com-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-chat-api-openapi.yml
- filename: kymaapi-com-completions-api-openapi.yml
  format: yaml
  label: kymaapi-com Completions API
  slug: kymaapi-com-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-completions-api-openapi.yml
- filename: kymaapi-com-credits-api-openapi.yml
  format: yaml
  label: kymaapi-com Credits API
  slug: kymaapi-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-credits-api-openapi.yml
- filename: kymaapi-com-decisions-api-openapi.yml
  format: yaml
  label: kymaapi-com Decisions API
  slug: kymaapi-com-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-decisions-api-openapi.yml
- filename: kymaapi-com-discovery-api-openapi.yml
  format: yaml
  label: kymaapi-com Discovery API
  slug: kymaapi-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-discovery-api-openapi.yml
- filename: kymaapi-com-embeddings-api-openapi.yml
  format: yaml
  label: kymaapi-com Embeddings API
  slug: kymaapi-com-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-embeddings-api-openapi.yml
- filename: kymaapi-com-images-api-openapi.yml
  format: yaml
  label: kymaapi-com Images API
  slug: kymaapi-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-images-api-openapi.yml
- filename: kymaapi-com-models-api-openapi.yml
  format: yaml
  label: kymaapi-com Models API
  slug: kymaapi-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-models-api-openapi.yml
- filename: kymaapi-com-video-api-openapi.yml
  format: yaml
  label: kymaapi-com Video API
  slug: kymaapi-com-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kymaapi-com/openapi/kymaapi-com-video-api-openapi.yml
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
  domain: kymaapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 05:24:37 2027 GMT
  host: kymaapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 03:37:16 2027 GMT
  host: docs.kymaapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: kymaapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for kymaapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: kymaapi-com
provider_slug: kymaapi-com
slug: kymaapi-com-domain-security
source_filename: kymaapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kymaapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:24:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kymaapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:37:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kymaapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kymaapi-com/security/kymaapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- LLM
- API Gateway
- Artificial Intelligence
- Machine Learning
- Developer Tools
---
