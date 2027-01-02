---
api_specs:
- filename: zeroentropy-admin-api-openapi.yml
  format: yaml
  label: ZeroEntropy Admin API
  slug: zeroentropy-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroentropy/openapi/zeroentropy-admin-api-openapi.yml
- filename: zeroentropy-collections-api-openapi.yml
  format: yaml
  label: ZeroEntropy Collections API
  slug: zeroentropy-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroentropy/openapi/zeroentropy-collections-api-openapi.yml
- filename: zeroentropy-documents-api-openapi.yml
  format: yaml
  label: ZeroEntropy Documents API
  slug: zeroentropy-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroentropy/openapi/zeroentropy-documents-api-openapi.yml
- filename: zeroentropy-models-api-openapi.yml
  format: yaml
  label: ZeroEntropy Models API
  slug: zeroentropy-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroentropy/openapi/zeroentropy-models-api-openapi.yml
- filename: zeroentropy-queries-api-openapi.yml
  format: yaml
  label: ZeroEntropy Queries API
  slug: zeroentropy-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroentropy/openapi/zeroentropy-queries-api-openapi.yml
- filename: zeroentropy-status-api-openapi.yml
  format: yaml
  label: ZeroEntropy Status API
  slug: zeroentropy-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroentropy/openapi/zeroentropy-status-api-openapi.yml
- filename: zeroentropy-usage-api-openapi.yml
  format: yaml
  label: ZeroEntropy Usage API
  slug: zeroentropy-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroentropy/openapi/zeroentropy-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zeroentropy.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 22:29:28 2027 GMT
  host: www.zeroentropy.dev
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.zeroentropy.dev
  https: false
  https_record:
    present: false
- host: api.zeroentropy.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZeroEntropy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZeroEntropy, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ZeroEntropy
provider_slug: zeroentropy
slug: zeroentropy-domain-security
source_filename: zeroentropy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zeroentropy.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 22:29:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.zeroentropy.dev\n  https_record:\n    present: false\n  https: false\n- host: api.zeroentropy.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: zeroentropy.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeroentropy/security/zeroentropy-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Enterprise Saas
- Artificial Intelligence
- Search
- Retrieval
- Embeddings
- Reranking
- RAG
---
