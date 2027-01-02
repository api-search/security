---
api_specs:
- filename: docupanda-analysis-api-openapi.yml
  format: yaml
  label: DocuPipe Analysis API
  slug: docupanda-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-analysis-api-openapi.yml
- filename: docupanda-account-api-openapi.yml
  format: yaml
  label: DocuPipe Account API
  slug: docupanda-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-account-api-openapi.yml
- filename: docupanda-classification-api-openapi.yml
  format: yaml
  label: DocuPipe Classification API
  slug: docupanda-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-classification-api-openapi.yml
- filename: docupanda-document-api-openapi.yml
  format: yaml
  label: DocuPipe Document API
  slug: docupanda-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-document-api-openapi.yml
- filename: docupanda-job-api-openapi.yml
  format: yaml
  label: DocuPipe Job API
  slug: docupanda-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-job-api-openapi.yml
- filename: docupanda-review-api-openapi.yml
  format: yaml
  label: DocuPipe Review API
  slug: docupanda-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-review-api-openapi.yml
- filename: docupanda-schema-api-openapi.yml
  format: yaml
  label: DocuPipe Schema API
  slug: docupanda-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-schema-api-openapi.yml
- filename: docupanda-standardization-api-openapi.yml
  format: yaml
  label: DocuPipe Standardization API
  slug: docupanda-standardization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-standardization-api-openapi.yml
- filename: docupanda-transformation-api-openapi.yml
  format: yaml
  label: DocuPipe Transformation API
  slug: docupanda-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-transformation-api-openapi.yml
- filename: docupanda-webhook-api-openapi.yml
  format: yaml
  label: DocuPipe Webhook API
  slug: docupanda-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-webhook-api-openapi.yml
- filename: docupanda-workflow-api-openapi.yml
  format: yaml
  label: DocuPipe Workflow API
  slug: docupanda-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-workflow-api-openapi.yml
- filename: docupanda-health-api-openapi.yml
  format: yaml
  label: DocuPipe Health API
  slug: docupanda-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docupanda/openapi/docupanda-health-api-openapi.yml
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
  domain: docupipe.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docupanda.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 04:09:57 2027 GMT
  host: www.docupipe.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 09:02:17 2027 GMT
  host: www.docupanda.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 03:42:48 2027 GMT
  host: docs.docupipe.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DocuPipe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DocuPipe, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DocuPipe
provider_slug: docupanda
slug: docupanda-domain-security
source_filename: docupanda-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.docupipe.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:09:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.docupanda.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:02:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.docupipe.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:42:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: docupipe.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: docupanda.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docupanda/security/docupanda-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Document Extraction
- Document Intelligence
- Intelligent Document Processing
- OCR
- Document AI
---
