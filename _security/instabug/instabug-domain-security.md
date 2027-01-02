---
api_specs:
- filename: instabug-webhooks-asyncapi.yml
  format: yaml
  label: Luciq Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/instabug/asyncapi/instabug-webhooks-asyncapi.yml
- filename: instabug-app-hangs-api-openapi.yml
  format: yaml
  label: Instabug (Luciq) App Hangs API
  slug: instabug-app-hangs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabug/openapi/instabug-app-hangs-api-openapi.yml
- filename: instabug-applications-api-openapi.yml
  format: yaml
  label: Instabug (Luciq) Applications API
  slug: instabug-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabug/openapi/instabug-applications-api-openapi.yml
- filename: instabug-bugs-api-openapi.yml
  format: yaml
  label: Instabug (Luciq) Bugs API
  slug: instabug-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabug/openapi/instabug-bugs-api-openapi.yml
- filename: instabug-crashes-api-openapi.yml
  format: yaml
  label: Instabug (Luciq) Crashes API
  slug: instabug-crashes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabug/openapi/instabug-crashes-api-openapi.yml
- filename: instabug-occurrences-api-openapi.yml
  format: yaml
  label: Instabug (Luciq) Occurrences API
  slug: instabug-occurrences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabug/openapi/instabug-occurrences-api-openapi.yml
- filename: instabug-reviews-api-openapi.yml
  format: yaml
  label: Instabug (Luciq) Reviews API
  slug: instabug-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabug/openapi/instabug-reviews-api-openapi.yml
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
  domain: luciq.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Feb 15 01:35:45 2027 GMT
  host: www.luciq.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 05:19:06 2027 GMT
  host: luciq.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:02:49 2027 GMT
  host: docs.luciq.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Instabug (Luciq) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instabug (Luciq), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Instabug (Luciq)
provider_slug: instabug
slug: instabug-domain-security
source_filename: instabug-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.luciq.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 01:35:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: luciq.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:19:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.luciq.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:02:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: luciq.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instabug/security/instabug-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- APM
- Application Performance Monitoring
- Bug Reporting
- Crash Reporting
- MCP
- Mobile
- Mobile Observability
- Observability
- Session Replay
---
