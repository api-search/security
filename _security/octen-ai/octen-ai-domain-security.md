---
api_specs:
- filename: octen-ai-answer-api-openapi.yml
  format: yaml
  label: Octen Answer API
  slug: octen-ai-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-answer-api-openapi.yml
- filename: octen-ai-broad-search-api-openapi.yml
  format: yaml
  label: Octen Broad Search API
  slug: octen-ai-broad-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-broad-search-api-openapi.yml
- filename: octen-ai-business-search-api-openapi.yml
  format: yaml
  label: Octen Business Search API
  slug: octen-ai-business-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-business-search-api-openapi.yml
- filename: octen-ai-embedding-api-openapi.yml
  format: yaml
  label: Octen Embedding API
  slug: octen-ai-embedding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-embedding-api-openapi.yml
- filename: octen-ai-extract-api-openapi.yml
  format: yaml
  label: Octen Extract API
  slug: octen-ai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-extract-api-openapi.yml
- filename: octen-ai-grounded-generation-api-openapi.yml
  format: yaml
  label: Octen Grounded Generation API
  slug: octen-ai-grounded-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-grounded-generation-api-openapi.yml
- filename: octen-ai-image-search-api-openapi.yml
  format: yaml
  label: Octen Image Search API
  slug: octen-ai-image-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-image-search-api-openapi.yml
- filename: octen-ai-images-api-openapi.yml
  format: yaml
  label: Octen Images API
  slug: octen-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-images-api-openapi.yml
- filename: octen-ai-messages-api-openapi.yml
  format: yaml
  label: Octen Messages API
  slug: octen-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-messages-api-openapi.yml
- filename: octen-ai-news-search-api-openapi.yml
  format: yaml
  label: Octen News Search API
  slug: octen-ai-news-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-news-search-api-openapi.yml
- filename: octen-ai-research-api-openapi.yml
  format: yaml
  label: Octen Research API
  slug: octen-ai-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-research-api-openapi.yml
- filename: octen-ai-search-api-openapi.yml
  format: yaml
  label: Octen Search API
  slug: octen-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-search-api-openapi.yml
- filename: octen-ai-video-search-api-openapi.yml
  format: yaml
  label: Octen Video Search API
  slug: octen-ai-video-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-video-search-api-openapi.yml
- filename: octen-ai-videos-api-openapi.yml
  format: yaml
  label: Octen Videos API
  slug: octen-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-videos-api-openapi.yml
- filename: octen-ai-vl-embedding-api-openapi.yml
  format: yaml
  label: Octen Vl Embedding API
  slug: octen-ai-vl-embedding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-vl-embedding-api-openapi.yml
- filename: octen-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Octen Chat Completions API
  slug: octen-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octen-ai/openapi/octen-ai-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "starfieldtech.com"
  - 0 iodef "mailto:security@octen.ai"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: octen.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 16 23:59:59 2027 GMT
  host: octen.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 06:05:11 2027 GMT
  host: docs.octen.ai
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
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: mcp.octen.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Octen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Octen
provider_slug: octen-ai
slug: octen-ai-domain-security
source_filename: octen-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: octen.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.octen.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:05:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.octen.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: octen.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"starfieldtech.com\"\n  - 0 iodef \"mailto:security@octen.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/octen-ai/security/octen-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- Web Search
- Artificial Intelligence
- LLM
- Embeddings
- Content Extraction
- Model Gateway
- MCP
- Agents
- Deep Research
- Company
---
