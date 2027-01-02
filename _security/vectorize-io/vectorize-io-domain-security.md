---
api_specs:
- filename: vectorize-io-ai-platform-connectors-api-openapi.yml
  format: yaml
  label: Vectorize AI Platform Connectors API
  slug: vectorize-io-ai-platform-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorize-io/openapi/vectorize-io-ai-platform-connectors-api-openapi.yml
- filename: vectorize-io-destination-connectors-api-openapi.yml
  format: yaml
  label: Vectorize Destination Connectors API
  slug: vectorize-io-destination-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorize-io/openapi/vectorize-io-destination-connectors-api-openapi.yml
- filename: vectorize-io-extraction-api-openapi.yml
  format: yaml
  label: Vectorize Extraction API
  slug: vectorize-io-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorize-io/openapi/vectorize-io-extraction-api-openapi.yml
- filename: vectorize-io-files-api-openapi.yml
  format: yaml
  label: Vectorize Files API
  slug: vectorize-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorize-io/openapi/vectorize-io-files-api-openapi.yml
- filename: vectorize-io-pipelines-api-openapi.yml
  format: yaml
  label: Vectorize Pipelines API
  slug: vectorize-io-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorize-io/openapi/vectorize-io-pipelines-api-openapi.yml
- filename: vectorize-io-source-connectors-api-openapi.yml
  format: yaml
  label: Vectorize Source Connectors API
  slug: vectorize-io-source-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorize-io/openapi/vectorize-io-source-connectors-api-openapi.yml
- filename: vectorize-io-uploads-api-openapi.yml
  format: yaml
  label: Vectorize Uploads API
  slug: vectorize-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorize-io/openapi/vectorize-io-uploads-api-openapi.yml
- filename: vectorize-io-workspaces-api-openapi.yml
  format: yaml
  label: Vectorize Workspaces API
  slug: vectorize-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorize-io/openapi/vectorize-io-workspaces-api-openapi.yml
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
  domain: vectorize.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 21 19:16:31 2027 GMT
  host: vectorize.io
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
- cert_expires: Jan 22 17:49:11 2027 GMT
  host: docs.vectorize.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 24 02:17:34 2027 GMT
  host: api.vectorize.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vectorize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vectorize, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vectorize
provider_slug: vectorize-io
slug: vectorize-io-domain-security
source_filename: vectorize-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vectorize.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:16:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.vectorize.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 17:49:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vectorize.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 02:17:34 2027 GMT\n  hsts: null\ndomains:\n- domain: vectorize.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vectorize-io/security/vectorize-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- RAG
- Vectorization
- Embeddings
- Retrieval
- Vector Search
---
