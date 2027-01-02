---
api_specs:
- filename: truefoundry-audio-api-openapi.yml
  format: yaml
  label: TrueFoundry Audio API
  slug: truefoundry-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truefoundry/openapi/truefoundry-audio-api-openapi.yml
- filename: truefoundry-batches-api-openapi.yml
  format: yaml
  label: TrueFoundry Batches API
  slug: truefoundry-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truefoundry/openapi/truefoundry-batches-api-openapi.yml
- filename: truefoundry-embeddings-api-openapi.yml
  format: yaml
  label: TrueFoundry Embeddings API
  slug: truefoundry-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truefoundry/openapi/truefoundry-embeddings-api-openapi.yml
- filename: truefoundry-files-api-openapi.yml
  format: yaml
  label: TrueFoundry Files API
  slug: truefoundry-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truefoundry/openapi/truefoundry-files-api-openapi.yml
- filename: truefoundry-images-api-openapi.yml
  format: yaml
  label: TrueFoundry Images API
  slug: truefoundry-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truefoundry/openapi/truefoundry-images-api-openapi.yml
- filename: truefoundry-models-api-openapi.yml
  format: yaml
  label: TrueFoundry Models API
  slug: truefoundry-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truefoundry/openapi/truefoundry-models-api-openapi.yml
- filename: truefoundry-moderations-api-openapi.yml
  format: yaml
  label: TrueFoundry Moderations API
  slug: truefoundry-moderations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truefoundry/openapi/truefoundry-moderations-api-openapi.yml
- filename: truefoundry-rerank-api-openapi.yml
  format: yaml
  label: TrueFoundry Rerank API
  slug: truefoundry-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truefoundry/openapi/truefoundry-rerank-api-openapi.yml
- filename: truefoundry-chat-completions-api-openapi.yml
  format: yaml
  label: TrueFoundry Chat Completions API
  slug: truefoundry-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truefoundry/openapi/truefoundry-chat-completions-api-openapi.yml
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
  domain: truefoundry.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: truefoundry.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 04:09:20 2027 GMT
  host: www.truefoundry.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 07:49:42 2027 GMT
  host: gateway.truefoundry.ai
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
- cert_expires: Mar  2 04:44:54 2027 GMT
  host: app.truefoundry.com
  hsts: null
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
name: TrueFoundry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrueFoundry, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TrueFoundry
provider_slug: truefoundry
slug: truefoundry-domain-security
source_filename: truefoundry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.truefoundry.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 04:09:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gateway.truefoundry.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 07:49:42 2027 GMT\n  hsts: false\n- host: app.truefoundry.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 04:44:54 2027 GMT\n  hsts: null\ndomains:\n- domain: truefoundry.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: truefoundry.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truefoundry/security/truefoundry-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Platform
- Enterprise AI
- Kubernetes
- LLM Gateway
- MLOps
- A2A
---
