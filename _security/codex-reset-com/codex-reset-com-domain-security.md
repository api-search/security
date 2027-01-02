---
api_specs:
- filename: codex-reset-com-data-api-openapi.yml
  format: yaml
  label: Codex Reset Data API
  slug: codex-reset-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-data-api-openapi.yml
- filename: codex-reset-com-effort-evidence-api-openapi.yml
  format: yaml
  label: Codex Reset Effort Evidence API
  slug: codex-reset-com-effort-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-effort-evidence-api-openapi.yml
- filename: codex-reset-com-feed-api-openapi.yml
  format: yaml
  label: Codex Reset Feed API
  slug: codex-reset-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-feed-api-openapi.yml
- filename: codex-reset-com-feed-xml-api-openapi.yml
  format: yaml
  label: Codex Reset Feed.xml API
  slug: codex-reset-com-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-feed-xml-api-openapi.yml
- filename: codex-reset-com-forecast-api-openapi.yml
  format: yaml
  label: Codex Reset Forecast API
  slug: codex-reset-com-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-forecast-api-openapi.yml
- filename: codex-reset-com-health-api-openapi.yml
  format: yaml
  label: Codex Reset Health API
  slug: codex-reset-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-health-api-openapi.yml
- filename: codex-reset-com-juice-api-openapi.yml
  format: yaml
  label: Codex Reset Juice API
  slug: codex-reset-com-juice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-juice-api-openapi.yml
- filename: codex-reset-com-push-api-openapi.yml
  format: yaml
  label: Codex Reset Push API
  slug: codex-reset-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-push-api-openapi.yml
- filename: codex-reset-com-reset-poll-api-openapi.yml
  format: yaml
  label: Codex Reset Reset Poll API
  slug: codex-reset-com-reset-poll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-reset-poll-api-openapi.yml
- filename: codex-reset-com-status-api-openapi.yml
  format: yaml
  label: Codex Reset Status API
  slug: codex-reset-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-status-api-openapi.yml
- filename: codex-reset-com-status-history-api-openapi.yml
  format: yaml
  label: Codex Reset Status History API
  slug: codex-reset-com-status-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-status-history-api-openapi.yml
- filename: codex-reset-com-timeline-api-openapi.yml
  format: yaml
  label: Codex Reset Timeline API
  slug: codex-reset-com-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-timeline-api-openapi.yml
- filename: codex-reset-com-usage-reference-api-openapi.yml
  format: yaml
  label: Codex Reset Usage Reference API
  slug: codex-reset-com-usage-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-usage-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: codex-reset.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 17:18:11 2027 GMT
  host: codex-reset.com
  hsts: true
  hsts_max_age: 31536000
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
name: Codex Reset Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Codex Reset, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Codex Reset
provider_slug: codex-reset-com
slug: codex-reset-com-domain-security
source_filename: codex-reset-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codex-reset.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:18:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: codex-reset.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codex-reset-com/security/codex-reset-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- OpenAI Codex
- Usage Limits
- Forecasting
- Alerts
- MCP
- Open Data
- Developer Tools
---
