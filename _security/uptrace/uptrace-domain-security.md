---
api_specs:
- filename: uptrace-alerts-api-openapi.yml
  format: yaml
  label: Uptrace Alerts API
  slug: uptrace-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrace/openapi/uptrace-alerts-api-openapi.yml
- filename: uptrace-annotations-api-openapi.yml
  format: yaml
  label: Uptrace Annotations API
  slug: uptrace-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrace/openapi/uptrace-annotations-api-openapi.yml
- filename: uptrace-dashboards-api-openapi.yml
  format: yaml
  label: Uptrace Dashboards API
  slug: uptrace-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrace/openapi/uptrace-dashboards-api-openapi.yml
- filename: uptrace-metrics-api-openapi.yml
  format: yaml
  label: Uptrace Metrics API
  slug: uptrace-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrace/openapi/uptrace-metrics-api-openapi.yml
- filename: uptrace-projects-api-openapi.yml
  format: yaml
  label: Uptrace Projects API
  slug: uptrace-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptrace/openapi/uptrace-projects-api-openapi.yml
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
  domain: uptrace.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: May 11 23:59:59 2027 GMT
  host: uptrace.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 07:22:28 2027 GMT
  host: api.uptrace.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Uptrace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uptrace, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Uptrace
provider_slug: uptrace
slug: uptrace-domain-security
source_filename: uptrace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uptrace.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: false\n- host: api.uptrace.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 07:22:28 2027 GMT\n  hsts: null\ndomains:\n- domain: uptrace.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uptrace/security/uptrace-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- APM
- Observability
- OpenTelemetry
- Distributed Tracing
- Monitoring
---
