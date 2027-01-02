---
api_specs:
- filename: landingai-classes-api-openapi.yml
  format: yaml
  label: Landing.ai Classes API
  slug: landingai-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-classes-api-openapi.yml
- filename: landingai-deployment-api-openapi.yml
  format: yaml
  label: Landing.ai Deployment API
  slug: landingai-deployment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-deployment-api-openapi.yml
- filename: landingai-extract-api-openapi.yml
  format: yaml
  label: Landing.ai Extract API
  slug: landingai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-extract-api-openapi.yml
- filename: landingai-image-api-openapi.yml
  format: yaml
  label: Landing.ai Image API
  slug: landingai-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-image-api-openapi.yml
- filename: landingai-metadata-api-openapi.yml
  format: yaml
  label: Landing.ai Metadata API
  slug: landingai-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-metadata-api-openapi.yml
- filename: landingai-metrics-api-openapi.yml
  format: yaml
  label: Landing.ai Metrics API
  slug: landingai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-metrics-api-openapi.yml
- filename: landingai-model-api-openapi.yml
  format: yaml
  label: Landing.ai Model API
  slug: landingai-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-model-api-openapi.yml
- filename: landingai-parse-api-openapi.yml
  format: yaml
  label: Landing.ai Parse API
  slug: landingai-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-parse-api-openapi.yml
- filename: landingai-project-api-openapi.yml
  format: yaml
  label: Landing.ai Project API
  slug: landingai-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-project-api-openapi.yml
- filename: landingai-snapshot-api-openapi.yml
  format: yaml
  label: Landing.ai Snapshot API
  slug: landingai-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-snapshot-api-openapi.yml
- filename: landingai-tags-api-openapi.yml
  format: yaml
  label: Landing.ai Tags API
  slug: landingai-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-tags-api-openapi.yml
- filename: landingai-tools-api-openapi.yml
  format: yaml
  label: Landing.ai Tools API
  slug: landingai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-tools-api-openapi.yml
- filename: landingai-training-api-openapi.yml
  format: yaml
  label: Landing.ai Training API
  slug: landingai-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingai/openapi/landingai-training-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: landing.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: landing.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 11:05:17 2027 GMT
  host: docs.landing.ai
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
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: api.landing.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Landing.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Landing.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Landing.ai
provider_slug: landingai
slug: landingai-domain-security
source_filename: landingai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: landing.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: false\n- host: docs.landing.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:05:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.landing.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: landing.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/landingai/security/landingai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Document Extraction
- Document Processing
- Computer Vision
- OCR
- Data Extraction
- Agents
- Developer Tools
---
