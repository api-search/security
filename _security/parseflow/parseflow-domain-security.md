---
api_specs:
- filename: parseflow-admin-api-openapi.yml
  format: yaml
  label: Parseflow Admin API
  slug: parseflow-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-admin-api-openapi.yml
- filename: parseflow-analyze-api-openapi.yml
  format: yaml
  label: Parseflow Analyze API
  slug: parseflow-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-analyze-api-openapi.yml
- filename: parseflow-batch-api-openapi.yml
  format: yaml
  label: Parseflow Batch API
  slug: parseflow-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-batch-api-openapi.yml
- filename: parseflow-billing-api-openapi.yml
  format: yaml
  label: Parseflow Billing API
  slug: parseflow-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-billing-api-openapi.yml
- filename: parseflow-health-api-openapi.yml
  format: yaml
  label: Parseflow Health API
  slug: parseflow-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-health-api-openapi.yml
- filename: parseflow-index-api-openapi.yml
  format: yaml
  label: Parseflow Index API
  slug: parseflow-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-index-api-openapi.yml
- filename: parseflow-jobs-api-openapi.yml
  format: yaml
  label: Parseflow Jobs API
  slug: parseflow-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-jobs-api-openapi.yml
- filename: parseflow-me-api-openapi.yml
  format: yaml
  label: Parseflow Me API
  slug: parseflow-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-me-api-openapi.yml
- filename: parseflow-pack-api-openapi.yml
  format: yaml
  label: Parseflow Pack API
  slug: parseflow-pack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-pack-api-openapi.yml
- filename: parseflow-process-api-openapi.yml
  format: yaml
  label: Parseflow Process API
  slug: parseflow-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-process-api-openapi.yml
- filename: parseflow-search-api-openapi.yml
  format: yaml
  label: Parseflow Search API
  slug: parseflow-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-search-api-openapi.yml
- filename: parseflow-stats-api-openapi.yml
  format: yaml
  label: Parseflow Stats API
  slug: parseflow-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-stats-api-openapi.yml
- filename: parseflow-usage-api-openapi.yml
  format: yaml
  label: Parseflow Usage API
  slug: parseflow-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-usage-api-openapi.yml
- filename: parseflow-webhooks-api-openapi.yml
  format: yaml
  label: Parseflow Webhooks API
  slug: parseflow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseflow/openapi/parseflow-webhooks-api-openapi.yml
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
  domain: parseflow.tech
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azurecontainerapps.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 15:31:57 2027 GMT
  host: docs.parseflow.tech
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
- host: parseflow-api.thankfulisland-fec0f8f2.westus2.azurecontainerapps.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Parseflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parseflow, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Parseflow
provider_slug: parseflow
slug: parseflow-domain-security
source_filename: parseflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.parseflow.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:31:57 2027 GMT\n  hsts: false\n- host: parseflow-api.thankfulisland-fec0f8f2.westus2.azurecontainerapps.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: parseflow.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: azurecontainerapps.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parseflow/security/parseflow-domain-security.yml
summary_line: TLSv1.3
tags:
- Document Parsing
- PDF
- OCR
- Text Extraction
- Document AI
- Search
- BYOK
- Async Jobs
- Webhook
- REST
---
