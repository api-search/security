---
api_specs:
- filename: args-auth-api-openapi.yml
  format: yaml
  label: args Auth API
  slug: args-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-auth-api-openapi.yml
- filename: args-bug-api-openapi.yml
  format: yaml
  label: args Bug API
  slug: args-bug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-bug-api-openapi.yml
- filename: args-build-api-openapi.yml
  format: yaml
  label: args Build API
  slug: args-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-build-api-openapi.yml
- filename: args-metrics-api-openapi.yml
  format: yaml
  label: args Metrics API
  slug: args-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-metrics-api-openapi.yml
- filename: args-migration-api-openapi.yml
  format: yaml
  label: args Migration API
  slug: args-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-migration-api-openapi.yml
- filename: args-organization-api-openapi.yml
  format: yaml
  label: args Organization API
  slug: args-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-organization-api-openapi.yml
- filename: args-question-api-openapi.yml
  format: yaml
  label: args Question API
  slug: args-question-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-question-api-openapi.yml
- filename: args-repository-api-openapi.yml
  format: yaml
  label: args Repository API
  slug: args-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-repository-api-openapi.yml
- filename: args-review-api-openapi.yml
  format: yaml
  label: args Review API
  slug: args-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-review-api-openapi.yml
- filename: args-runner-api-openapi.yml
  format: yaml
  label: args Runner API
  slug: args-runner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-runner-api-openapi.yml
- filename: args-task-api-openapi.yml
  format: yaml
  label: args Task API
  slug: args-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-task-api-openapi.yml
- filename: args-user-api-openapi.yml
  format: yaml
  label: args User API
  slug: args-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-user-api-openapi.yml
- filename: args-webhook-api-openapi.yml
  format: yaml
  label: args Webhook API
  slug: args-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-webhook-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: args.io
  spf: true
hosts:
- cert_expires: Jan 21 23:52:02 2027 GMT
  host: args.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: args Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for args, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: args
provider_slug: args
slug: args-domain-security
source_filename: args-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: args.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:52:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: args.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/args/security/args-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Version Control
- Source Code Hosting
- Code Review
- Developer Tools
- CI/CD
- Open Source
---
