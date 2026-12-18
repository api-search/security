---
api_specs:
- filename: evergrove-analysis-api-openapi.yml
  format: yaml
  label: Evergrove Analysis API
  slug: evergrove-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-analysis-api-openapi.yml
- filename: evergrove-analysis-result-api-openapi.yml
  format: yaml
  label: Evergrove Analysis Result API
  slug: evergrove-analysis-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-analysis-result-api-openapi.yml
- filename: evergrove-annotations-api-openapi.yml
  format: yaml
  label: Evergrove Annotations API
  slug: evergrove-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-annotations-api-openapi.yml
- filename: evergrove-annotations-by-analysis-result-id-api-openapi.yml
  format: yaml
  label: Evergrove Annotations By Analysis Result Id API
  slug: evergrove-annotations-by-analysis-result-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-annotations-by-analysis-result-id-api-openapi.yml
- filename: evergrove-callback-api-openapi.yml
  format: yaml
  label: Evergrove Callback API
  slug: evergrove-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-callback-api-openapi.yml
- filename: evergrove-error-categories-api-openapi.yml
  format: yaml
  label: Evergrove Error Categories API
  slug: evergrove-error-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-error-categories-api-openapi.yml
- filename: evergrove-health-api-openapi.yml
  format: yaml
  label: Evergrove Health API
  slug: evergrove-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-health-api-openapi.yml
- filename: evergrove-manual-call-batches-api-openapi.yml
  format: yaml
  label: Evergrove Manual Call Batches API
  slug: evergrove-manual-call-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-manual-call-batches-api-openapi.yml
- filename: evergrove-metrics-api-openapi.yml
  format: yaml
  label: Evergrove Metrics API
  slug: evergrove-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-metrics-api-openapi.yml
- filename: evergrove-presigned-download-url-api-openapi.yml
  format: yaml
  label: Evergrove Presigned Download Url API
  slug: evergrove-presigned-download-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-presigned-download-url-api-openapi.yml
- filename: evergrove-presigned-upload-url-api-openapi.yml
  format: yaml
  label: Evergrove Presigned Upload Url API
  slug: evergrove-presigned-upload-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-presigned-upload-url-api-openapi.yml
- filename: evergrove-process-api-openapi.yml
  format: yaml
  label: Evergrove Process API
  slug: evergrove-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-process-api-openapi.yml
- filename: evergrove-recordings-api-openapi.yml
  format: yaml
  label: Evergrove Recordings API
  slug: evergrove-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-recordings-api-openapi.yml
- filename: evergrove-retry-api-openapi.yml
  format: yaml
  label: Evergrove Retry API
  slug: evergrove-retry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-retry-api-openapi.yml
- filename: evergrove-scheduler-api-openapi.yml
  format: yaml
  label: Evergrove Scheduler API
  slug: evergrove-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-scheduler-api-openapi.yml
- filename: evergrove-tasks-api-openapi.yml
  format: yaml
  label: Evergrove Tasks API
  slug: evergrove-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-tasks-api-openapi.yml
- filename: evergrove-transcripts-api-openapi.yml
  format: yaml
  label: Evergrove Transcripts API
  slug: evergrove-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-transcripts-api-openapi.yml
- filename: evergrove-webhooks-api-openapi.yml
  format: yaml
  label: Evergrove Webhooks API
  slug: evergrove-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: evergrovelabs.com
  spf: true
hosts:
- cert_expires: Jan 15 07:46:00 2027 GMT
  host: www.evergrovelabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Evergrove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Evergrove, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Evergrove
provider_slug: evergrove
slug: evergrove-domain-security
source_filename: evergrove-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.evergrovelabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 07:46:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: evergrovelabs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evergrove/security/evergrove-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Contact Center
- Workers Compensation
- Insurance
- Healthcare
- Voice
- Outbound Calling
- Y Combinator
---
