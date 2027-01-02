---
api_specs:
- filename: kaeso-app-agents-api-openapi.yml
  format: yaml
  label: Kaeso Agents API
  slug: kaeso-app-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-agents-api-openapi.yml
- filename: kaeso-app-auth-api-openapi.yml
  format: yaml
  label: Kaeso Auth API
  slug: kaeso-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-auth-api-openapi.yml
- filename: kaeso-app-instance-api-openapi.yml
  format: yaml
  label: Kaeso Instance API
  slug: kaeso-app-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-instance-api-openapi.yml
- filename: kaeso-app-logs-api-openapi.yml
  format: yaml
  label: Kaeso Logs API
  slug: kaeso-app-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-logs-api-openapi.yml
- filename: kaeso-app-me-api-openapi.yml
  format: yaml
  label: Kaeso Me API
  slug: kaeso-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-me-api-openapi.yml
- filename: kaeso-app-models-api-openapi.yml
  format: yaml
  label: Kaeso Models API
  slug: kaeso-app-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-models-api-openapi.yml
- filename: kaeso-app-orgs-api-openapi.yml
  format: yaml
  label: Kaeso Orgs API
  slug: kaeso-app-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-orgs-api-openapi.yml
- filename: kaeso-app-projects-api-openapi.yml
  format: yaml
  label: Kaeso Projects API
  slug: kaeso-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-projects-api-openapi.yml
- filename: kaeso-app-response-cache-api-openapi.yml
  format: yaml
  label: Kaeso Response Cache API
  slug: kaeso-app-response-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-response-cache-api-openapi.yml
- filename: kaeso-app-stored-responses-api-openapi.yml
  format: yaml
  label: Kaeso Stored Responses API
  slug: kaeso-app-stored-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaeso-app/openapi/kaeso-app-stored-responses-api-openapi.yml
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
  domain: kaeso.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 14:56:36 2027 GMT
  host: kaeso.app
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  2 14:56:36 2027 GMT
  host: docs.kaeso.app
  hsts: true
  hsts_max_age: 63072000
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
- host: api.kaeso.app
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kaeso Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaeso, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kaeso
provider_slug: kaeso-app
slug: kaeso-app-domain-security
source_filename: kaeso-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaeso.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:56:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kaeso.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:56:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.kaeso.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kaeso.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaeso-app/security/kaeso-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Open Source
- Rust
- Self-Hosted
- Gateways
- LLM
---
