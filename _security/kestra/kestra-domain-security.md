---
api_specs:
- filename: kestra-executions-api-openapi.yml
  format: yaml
  label: Kestra Executions API
  slug: kestra-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kestra/openapi/kestra-executions-api-openapi.yml
- filename: kestra-files-api-openapi.yml
  format: yaml
  label: Kestra Files API
  slug: kestra-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kestra/openapi/kestra-files-api-openapi.yml
- filename: kestra-flows-api-openapi.yml
  format: yaml
  label: Kestra Flows API
  slug: kestra-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kestra/openapi/kestra-flows-api-openapi.yml
- filename: kestra-namespaces-api-openapi.yml
  format: yaml
  label: Kestra Namespaces API
  slug: kestra-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kestra/openapi/kestra-namespaces-api-openapi.yml
- filename: kestra-triggers-api-openapi.yml
  format: yaml
  label: Kestra Triggers API
  slug: kestra-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kestra/openapi/kestra-triggers-api-openapi.yml
- filename: kestra-kv-store-api-openapi.yml
  format: yaml
  label: Kestra KV Store API
  slug: kestra-kv-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kestra/openapi/kestra-kv-store-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kestra.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 24 15:25:34 2027 GMT
  host: www.kestra.io
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 24 23:00:44 2027 GMT
  host: kestra.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kestra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kestra, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kestra
provider_slug: kestra
slug: kestra-domain-security
source_filename: kestra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kestra.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 15:25:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: kestra.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:00:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: kestra.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kestra/security/kestra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Automation
- Data Pipeline
- Event-Driven
- Orchestration
- Workflows
---
