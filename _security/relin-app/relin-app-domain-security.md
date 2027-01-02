---
api_specs:
- filename: relin-app-alerts-api-openapi.yml
  format: yaml
  label: Relin Alerts API
  slug: relin-app-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-alerts-api-openapi.yml
- filename: relin-app-api-keys-api-openapi.yml
  format: yaml
  label: Relin API keys API
  slug: relin-app-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-api-keys-api-openapi.yml
- filename: relin-app-dispatch-apps-api-openapi.yml
  format: yaml
  label: Relin Dispatch apps API
  slug: relin-app-dispatch-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-dispatch-apps-api-openapi.yml
- filename: relin-app-endpoints-api-openapi.yml
  format: yaml
  label: Relin Endpoints API
  slug: relin-app-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-endpoints-api-openapi.yml
- filename: relin-app-event-types-api-openapi.yml
  format: yaml
  label: Relin Event types API
  slug: relin-app-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-event-types-api-openapi.yml
- filename: relin-app-events-api-openapi.yml
  format: yaml
  label: Relin Events API
  slug: relin-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-events-api-openapi.yml
- filename: relin-app-messages-api-openapi.yml
  format: yaml
  label: Relin Messages API
  slug: relin-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-messages-api-openapi.yml
- filename: relin-app-metrics-api-openapi.yml
  format: yaml
  label: Relin Metrics API
  slug: relin-app-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-metrics-api-openapi.yml
- filename: relin-app-recipients-api-openapi.yml
  format: yaml
  label: Relin Recipients API
  slug: relin-app-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-recipients-api-openapi.yml
- filename: relin-app-retries-api-openapi.yml
  format: yaml
  label: Relin Retries API
  slug: relin-app-retries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-retries-api-openapi.yml
- filename: relin-app-workspace-api-openapi.yml
  format: yaml
  label: Relin Workspace API
  slug: relin-app-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-workspace-api-openapi.yml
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
  domain: relin.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 17:31:59 2027 GMT
  host: relin.app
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Relin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Relin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Relin
provider_slug: relin-app
slug: relin-app-domain-security
source_filename: relin-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: relin.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 17:31:59 2027 GMT\n  hsts: false\ndomains:\n- domain: relin.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relin-app/security/relin-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Webhook
- Reliability
- Monitoring
- Integration
- Alerts
---
