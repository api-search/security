---
api_specs:
- filename: conxai-annotations-api-openapi.yml
  format: yaml
  label: Conxai Annotations API
  slug: conxai-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-annotations-api-openapi.yml
- filename: conxai-camera-api-openapi.yml
  format: yaml
  label: Conxai Camera API
  slug: conxai-camera-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-camera-api-openapi.yml
- filename: conxai-document-types-api-openapi.yml
  format: yaml
  label: Conxai Document Types API
  slug: conxai-document-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-document-types-api-openapi.yml
- filename: conxai-documents-api-openapi.yml
  format: yaml
  label: Conxai Documents API
  slug: conxai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-documents-api-openapi.yml
- filename: conxai-exports-api-openapi.yml
  format: yaml
  label: Conxai Exports API
  slug: conxai-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-exports-api-openapi.yml
- filename: conxai-images-api-openapi.yml
  format: yaml
  label: Conxai Images API
  slug: conxai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-images-api-openapi.yml
- filename: conxai-integrations-api-openapi.yml
  format: yaml
  label: Conxai Integrations API
  slug: conxai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-integrations-api-openapi.yml
- filename: conxai-production-tracking-api-openapi.yml
  format: yaml
  label: Conxai Production Tracking API
  slug: conxai-production-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-production-tracking-api-openapi.yml
- filename: conxai-project-api-openapi.yml
  format: yaml
  label: Conxai Project API
  slug: conxai-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-project-api-openapi.yml
- filename: conxai-projects-api-openapi.yml
  format: yaml
  label: Conxai Projects API
  slug: conxai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-projects-api-openapi.yml
- filename: conxai-samples-api-openapi.yml
  format: yaml
  label: Conxai Samples API
  slug: conxai-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-samples-api-openapi.yml
- filename: conxai-schema-api-openapi.yml
  format: yaml
  label: Conxai Schema API
  slug: conxai-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-schema-api-openapi.yml
- filename: conxai-summary-table-api-openapi.yml
  format: yaml
  label: Conxai Summary Table API
  slug: conxai-summary-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-summary-table-api-openapi.yml
- filename: conxai-use-cases-api-openapi.yml
  format: yaml
  label: Conxai Use Cases API
  slug: conxai-use-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-use-cases-api-openapi.yml
- filename: conxai-users-api-openapi.yml
  format: yaml
  label: Conxai Users API
  slug: conxai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-users-api-openapi.yml
- filename: conxai-workflow-api-openapi.yml
  format: yaml
  label: Conxai Workflow API
  slug: conxai-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-workflow-api-openapi.yml
- filename: conxai-workflow-table-api-openapi.yml
  format: yaml
  label: Conxai Workflow Table API
  slug: conxai-workflow-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conxai/openapi/conxai-workflow-table-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: conxai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 25 14:29:41 2027 GMT
  host: www.conxai.com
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: conxai.readme.io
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
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: customer.conxai.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Conxai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conxai, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Conxai
provider_slug: conxai
slug: conxai-domain-security
source_filename: conxai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.conxai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:29:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: conxai.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: customer.conxai.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: conxai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conxai/security/conxai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Construction
- AEC
- Artificial Intelligence
- Document Processing
- Computer Vision
- AI Agents
- Machine Learning
---
