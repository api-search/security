---
api_specs:
- filename: superlog-api-keys-api-openapi.yml
  format: yaml
  label: Superlog API keys API
  slug: superlog-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superlog/openapi/superlog-api-keys-api-openapi.yml
- filename: superlog-github-integration-api-openapi.yml
  format: yaml
  label: Superlog GitHub integration API
  slug: superlog-github-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superlog/openapi/superlog-github-integration-api-openapi.yml
- filename: superlog-projects-api-openapi.yml
  format: yaml
  label: Superlog Projects API
  slug: superlog-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superlog/openapi/superlog-projects-api-openapi.yml
- filename: superlog-telemetry-read-api-openapi.yml
  format: yaml
  label: Superlog Telemetry read API
  slug: superlog-telemetry-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superlog/openapi/superlog-telemetry-read-api-openapi.yml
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
  domain: superlog.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 16:52:08 2027 GMT
  host: www.superlog.sh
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
- cert_expires: Feb 27 15:36:48 2027 GMT
  host: docs.superlog.sh
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: May 10 23:59:59 2027 GMT
  host: api.superlog.sh
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Superlog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superlog, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Superlog
provider_slug: superlog
slug: superlog-domain-security
source_filename: superlog-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.superlog.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 16:52:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.superlog.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:36:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.superlog.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: superlog.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superlog/security/superlog-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Observability
- OpenTelemetry
- Monitoring
- Logging
- Tracing
- Metrics
- Incident Management
- AI Agents
- MCP
- Developer Tools
---
