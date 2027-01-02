---
api_specs:
- filename: workflows
  format: yaml
  label: Xceptor Workflow API
  slug: xceptor-workflow-api
  spec_type: Postman
  url: https://www.postman.com/xceptor/workspace/workflows
- filename: xceptor-authentication-api-openapi.yml
  format: yaml
  label: Xceptor Authentication API
  slug: xceptor-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-authentication-api-openapi.yml
- filename: xceptor-data-sources-api-openapi.yml
  format: yaml
  label: Xceptor Data Sources API
  slug: xceptor-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-data-sources-api-openapi.yml
- filename: xceptor-documents-api-openapi.yml
  format: yaml
  label: Xceptor Documents API
  slug: xceptor-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-documents-api-openapi.yml
- filename: xceptor-extraction-api-openapi.yml
  format: yaml
  label: Xceptor Extraction API
  slug: xceptor-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-extraction-api-openapi.yml
- filename: xceptor-health-api-openapi.yml
  format: yaml
  label: Xceptor Health API
  slug: xceptor-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-health-api-openapi.yml
- filename: xceptor-jobs-api-openapi.yml
  format: yaml
  label: Xceptor Jobs API
  slug: xceptor-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-jobs-api-openapi.yml
- filename: xceptor-templates-api-openapi.yml
  format: yaml
  label: Xceptor Templates API
  slug: xceptor-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-templates-api-openapi.yml
- filename: xceptor-workflow-runs-api-openapi.yml
  format: yaml
  label: Xceptor Workflow Runs API
  slug: xceptor-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-workflow-runs-api-openapi.yml
- filename: xceptor-workflow-steps-api-openapi.yml
  format: yaml
  label: Xceptor Workflow Steps API
  slug: xceptor-workflow-steps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-workflow-steps-api-openapi.yml
- filename: xceptor-workflows-api-openapi.yml
  format: yaml
  label: Xceptor Workflows API
  slug: xceptor-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xceptor/openapi/xceptor-workflows-api-openapi.yml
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
  domain: xceptor.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- host: portal.xceptor.com
  https: false
  https_record:
    present: false
- cert_expires: Jan 21 16:29:56 2027 GMT
  host: www.xceptor.com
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
- host: api.xceptor.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Xceptor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xceptor, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Xceptor
provider_slug: xceptor
slug: xceptor-domain-security
source_filename: xceptor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portal.xceptor.com\n  https_record:\n    present: false\n  https: false\n- host: www.xceptor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 16:29:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.xceptor.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: xceptor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xceptor/security/xceptor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Integration
- Data Automation
- Data Extraction
- Document Processing
- ETL
- Financial Data
- Financial Services
- Intelligent Document Processing
- Reconciliation
- Trade Operations
---
