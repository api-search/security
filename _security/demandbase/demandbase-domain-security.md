---
api_specs:
- filename: demandbase-activities-management-api-openapi.yml
  format: yaml
  label: Demandbase Activities Management API
  slug: demandbase-activities-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-activities-management-api-openapi.yml
- filename: demandbase-asynchronous-batch-api-api-openapi.yml
  format: yaml
  label: Demandbase Asynchronous (Batch) API
  slug: demandbase-asynchronous-batch-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-asynchronous-batch-api-api-openapi.yml
- filename: demandbase-auth-api-openapi.yml
  format: yaml
  label: Demandbase Auth API
  slug: demandbase-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-auth-api-openapi.yml
- filename: demandbase-company-intent-api-openapi.yml
  format: yaml
  label: Demandbase Company Intent API
  slug: demandbase-company-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-company-intent-api-openapi.yml
- filename: demandbase-create-export-job-api-openapi.yml
  format: yaml
  label: Demandbase Create Export Job API
  slug: demandbase-create-export-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-create-export-job-api-openapi.yml
- filename: demandbase-credit-usage-api-openapi.yml
  format: yaml
  label: Demandbase Credit Usage API
  slug: demandbase-credit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-credit-usage-api-openapi.yml
- filename: demandbase-custom-sources-api-openapi.yml
  format: yaml
  label: Demandbase Custom Sources API
  slug: demandbase-custom-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-custom-sources-api-openapi.yml
- filename: demandbase-field-mappings-api-openapi.yml
  format: yaml
  label: Demandbase Field Mappings API
  slug: demandbase-field-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-field-mappings-api-openapi.yml
- filename: demandbase-get-fields-api-openapi.yml
  format: yaml
  label: Demandbase Get Fields API
  slug: demandbase-get-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-get-fields-api-openapi.yml
- filename: demandbase-get-job-details-api-openapi.yml
  format: yaml
  label: Demandbase Get Job Details API
  slug: demandbase-get-job-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-get-job-details-api-openapi.yml
- filename: demandbase-get-reference-data-api-openapi.yml
  format: yaml
  label: Demandbase Get Reference Data API
  slug: demandbase-get-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-get-reference-data-api-openapi.yml
- filename: demandbase-import-job-api-openapi.yml
  format: yaml
  label: Demandbase Import Job API
  slug: demandbase-import-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-import-job-api-openapi.yml
- filename: demandbase-reference-tables-api-openapi.yml
  format: yaml
  label: Demandbase Reference Tables API
  slug: demandbase-reference-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-reference-tables-api-openapi.yml
- filename: demandbase-subscription-api-api-openapi.yml
  format: yaml
  label: Demandbase Subscription API
  slug: demandbase-subscription-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-subscription-api-api-openapi.yml
- filename: demandbase-sync-api-api-openapi.yml
  format: yaml
  label: Demandbase Sync API
  slug: demandbase-sync-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-sync-api-api-openapi.yml
- filename: demandbase-user-management-api-openapi.yml
  format: yaml
  label: Demandbase User Management API
  slug: demandbase-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandbase/openapi/demandbase-user-management-api-openapi.yml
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
  domain: demandbase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - miro
  - openai
hosts:
- cert_expires: Mar  5 06:49:41 2027 GMT
  host: www.demandbase.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 21:26:07 2027 GMT
  host: developer.demandbase.com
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
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: gateway.demandbase.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Demandbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Demandbase, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Demandbase
provider_slug: demandbase
slug: demandbase-domain-security
source_filename: demandbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.demandbase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 06:49:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.demandbase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:26:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gateway.demandbase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: demandbase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - miro\n\
  \  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/demandbase/security/demandbase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Account Based Marketing
- Advertising
- AI Agents
- B2B Marketing
- Company Data
- Contact Data
- Data Enrichment
- Intent Data
- MCP
- Personalization
- Sales Intelligence
- Technographics
---
