---
api_specs:
- filename: marqo-documents-api-openapi.yml
  format: yaml
  label: Marqo Documents API
  slug: marqo-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marqo/openapi/marqo-documents-api-openapi.yml
- filename: marqo-embeddings-api-openapi.yml
  format: yaml
  label: Marqo Embeddings API
  slug: marqo-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marqo/openapi/marqo-embeddings-api-openapi.yml
- filename: marqo-indexes-api-openapi.yml
  format: yaml
  label: Marqo Indexes API
  slug: marqo-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marqo/openapi/marqo-indexes-api-openapi.yml
- filename: marqo-models-api-openapi.yml
  format: yaml
  label: Marqo Models API
  slug: marqo-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marqo/openapi/marqo-models-api-openapi.yml
- filename: marqo-recommendations-api-openapi.yml
  format: yaml
  label: Marqo Recommendations API
  slug: marqo-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marqo/openapi/marqo-recommendations-api-openapi.yml
- filename: marqo-search-api-openapi.yml
  format: yaml
  label: Marqo Search API
  slug: marqo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marqo/openapi/marqo-search-api-openapi.yml
- filename: marqo-telemetry-api-openapi.yml
  format: yaml
  label: Marqo Telemetry API
  slug: marqo-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marqo/openapi/marqo-telemetry-api-openapi.yml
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
  domain: marqo.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 01:07:10 2027 GMT
  host: www.marqo.ai
  hsts: false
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
- cert_expires: Feb  9 09:33:30 2027 GMT
  host: docs.marqo.ai
  hsts: false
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
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: api.marqo.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Marqo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Marqo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Marqo
provider_slug: marqo
slug: marqo-domain-security
source_filename: marqo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.marqo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:07:10 2027 GMT\n  hsts: false\n- host: docs.marqo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:33:30 2027 GMT\n  hsts: false\n- host: api.marqo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: marqo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marqo/security/marqo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vector Search
- Multi-Modal
- Semantic Search
- Embeddings
- Artificial Intelligence
- Machine Learning
- Open Source
- Ecommerce Search
---
