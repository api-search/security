---
api_specs:
- filename: datadog-apm-spans-api-openapi.yml
  format: yaml
  label: Datadog APM Spans API
  slug: datadog-apm-spans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadog-apm/openapi/datadog-apm-spans-api-openapi.yml
- filename: datadog-apm-spans-metrics-api-openapi.yml
  format: yaml
  label: Datadog APM Spans Metrics API
  slug: datadog-apm-spans-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadog-apm/openapi/datadog-apm-spans-metrics-api-openapi.yml
- filename: datadog-apm-apm-api-openapi.yml
  format: yaml
  label: Datadog APM API
  slug: datadog-apm-apm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadog-apm/openapi/datadog-apm-apm-api-openapi.yml
- filename: datadog-apm-apm-retention-filters-api-openapi.yml
  format: yaml
  label: Datadog APM Retention Filters API
  slug: datadog-apm-apm-retention-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadog-apm/openapi/datadog-apm-apm-retention-filters-api-openapi.yml
- filename: datadog-apm-service-definition-api-openapi.yml
  format: yaml
  label: Datadog APM Service Definition API
  slug: datadog-apm-service-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadog-apm/openapi/datadog-apm-service-definition-api-openapi.yml
- filename: datadog-apm-service-level-objective-corrections-api-openapi.yml
  format: yaml
  label: Datadog APM Service Level Objective Corrections API
  slug: datadog-apm-service-level-objective-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadog-apm/openapi/datadog-apm-service-level-objective-corrections-api-openapi.yml
- filename: datadog-apm-service-level-objectives-api-openapi.yml
  format: yaml
  label: Datadog APM Service Level Objectives API
  slug: datadog-apm-service-level-objectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadog-apm/openapi/datadog-apm-service-level-objectives-api-openapi.yml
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
  domain: datadoghq.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.datadoghq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 12 23:59:59 2027 GMT
  host: docs.datadoghq.com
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
- cert_expires: Jun 25 23:59:59 2027 GMT
  host: api.datadoghq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Datadog APM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datadog APM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Datadog APM
provider_slug: datadog-apm
slug: datadog-apm-domain-security
source_filename: datadog-apm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.datadoghq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.datadoghq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.datadoghq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: datadoghq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - stripe\n  mx: 7\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datadog-apm/security/datadog-apm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- APM
- Distributed Tracing
- Microservices
- Observability
- Performance Monitoring
- Spans
- SLO
- Service Catalog
- OpenTelemetry
- MCP
---
