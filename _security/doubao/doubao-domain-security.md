---
api_specs:
- filename: doubao-batch-api-openapi.yml
  format: yaml
  label: ByteDance Doubao Batch API
  slug: doubao-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doubao/openapi/doubao-batch-api-openapi.yml
- filename: doubao-embeddings-api-openapi.yml
  format: yaml
  label: ByteDance Doubao Embeddings API
  slug: doubao-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doubao/openapi/doubao-embeddings-api-openapi.yml
- filename: doubao-images-api-openapi.yml
  format: yaml
  label: ByteDance Doubao Images API
  slug: doubao-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doubao/openapi/doubao-images-api-openapi.yml
- filename: doubao-videos-api-openapi.yml
  format: yaml
  label: ByteDance Doubao Videos API
  slug: doubao-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doubao/openapi/doubao-videos-api-openapi.yml
- filename: doubao-chat-completions-api-openapi.yml
  format: yaml
  label: ByteDance Doubao Chat Completions API
  slug: doubao-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doubao/openapi/doubao-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: volcengine.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: volces.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 23:59:59 2027 GMT
  host: www.volcengine.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: ark.cn-beijing.volces.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ByteDance Doubao Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ByteDance Doubao, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ByteDance Doubao
provider_slug: doubao
slug: doubao-domain-security
source_filename: doubao-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.volcengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ark.cn-beijing.volces.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: volcengine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: volces.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doubao/security/doubao-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- ByteDance
- Multi-Modal
- Volcano Engine
---
