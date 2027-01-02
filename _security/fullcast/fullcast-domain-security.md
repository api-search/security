---
api_specs:
- filename: fullcast-copilot-api-api-openapi.yml
  format: yaml
  label: Fullcast Copilot API
  slug: fullcast-copilot-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullcast/openapi/fullcast-copilot-api-api-openapi.yml
- filename: fullcast-mcp-info-api-openapi.yml
  format: yaml
  label: Fullcast Mcp Info API
  slug: fullcast-mcp-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullcast/openapi/fullcast-mcp-info-api-openapi.yml
- filename: fullcast-well-known-api-openapi.yml
  format: yaml
  label: Fullcast .well Known API
  slug: fullcast-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullcast/openapi/fullcast-well-known-api-openapi.yml
- filename: fullcast-oauth-api-openapi.yml
  format: yaml
  label: Fullcast OAUTH API
  slug: fullcast-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullcast/openapi/fullcast-oauth-api-openapi.yml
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
  domain: fullcast.com
  mta_sts: false
  mx: 6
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
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fullcast.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 25 18:39:17 2027 GMT
  host: www.fullcast.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 11:12:59 2027 GMT
  host: support.fullcast.com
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
- cert_expires: May 19 23:59:59 2027 GMT
  host: app.fullcast.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fullcast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fullcast, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fullcast
provider_slug: fullcast
slug: fullcast-domain-security
source_filename: fullcast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fullcast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:39:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.fullcast.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 11:12:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.fullcast.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: fullcast.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - slack\n  mx: 6\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fullcast.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fullcast/security/fullcast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise
- Revenue Operations
- Sales Planning
- Territory Management
- Go-To-Market
- Incentive Compensation
- Forecasting
- Lead Routing
- MCP
- AI Agents
- Sales Compensation
---
