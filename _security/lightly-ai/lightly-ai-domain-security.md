---
api_specs:
- filename: lightly-ai-datasets-api-openapi.yml
  format: yaml
  label: Lightly Datasets API
  slug: lightly-ai-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightly-ai/openapi/lightly-ai-datasets-api-openapi.yml
- filename: lightly-ai-embeddings-api-openapi.yml
  format: yaml
  label: Lightly Embeddings API
  slug: lightly-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightly-ai/openapi/lightly-ai-embeddings-api-openapi.yml
- filename: lightly-ai-jobs-api-openapi.yml
  format: yaml
  label: Lightly Jobs API
  slug: lightly-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightly-ai/openapi/lightly-ai-jobs-api-openapi.yml
- filename: lightly-ai-samples-api-openapi.yml
  format: yaml
  label: Lightly Samples API
  slug: lightly-ai-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightly-ai/openapi/lightly-ai-samples-api-openapi.yml
- filename: lightly-ai-selection-api-openapi.yml
  format: yaml
  label: Lightly Selection API
  slug: lightly-ai-selection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightly-ai/openapi/lightly-ai-selection-api-openapi.yml
- filename: lightly-ai-tags-api-openapi.yml
  format: yaml
  label: Lightly Tags API
  slug: lightly-ai-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightly-ai/openapi/lightly-ai-tags-api-openapi.yml
- filename: lightly-ai-data-sources-api-openapi.yml
  format: yaml
  label: Lightly Data Sources API
  slug: lightly-ai-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightly-ai/openapi/lightly-ai-data-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - cdn.webflow.com.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: lightly.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 10 13:04:01 2027 GMT
  host: www.lightly.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 29 03:11:30 2027 GMT
  host: docs.lightly.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 21:11:33 2027 GMT
  host: api.lightly.ai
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
name: Lightly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Lightly
provider_slug: lightly-ai
slug: lightly-ai-domain-security
source_filename: lightly-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lightly.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:04:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.lightly.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 03:11:30 2027 GMT\n  hsts: false\n- host: api.lightly.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 21:11:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lightly.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - cdn.webflow.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightly-ai/security/lightly-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Computer Vision
- Data Curation
- Active Learning
- Embeddings
---
