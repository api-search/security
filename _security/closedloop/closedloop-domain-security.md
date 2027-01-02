---
api_specs:
- filename: closedloop-analytics-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Analytics API
  slug: closedloop-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-analytics-api-openapi.yml
- filename: closedloop-competitors-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Competitors API
  slug: closedloop-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-competitors-api-openapi.yml
- filename: closedloop-context-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Context API
  slug: closedloop-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-context-api-openapi.yml
- filename: closedloop-customers-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Customers API
  slug: closedloop-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-customers-api-openapi.yml
- filename: closedloop-features-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Features API
  slug: closedloop-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-features-api-openapi.yml
- filename: closedloop-insights-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Insights API
  slug: closedloop-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-insights-api-openapi.yml
- filename: closedloop-integrations-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Integrations API
  slug: closedloop-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-integrations-api-openapi.yml
- filename: closedloop-meta-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Meta API
  slug: closedloop-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-meta-api-openapi.yml
- filename: closedloop-products-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Products API
  slug: closedloop-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-products-api-openapi.yml
- filename: closedloop-themes-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Themes API
  slug: closedloop-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-themes-api-openapi.yml
- filename: closedloop-usage-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Usage API
  slug: closedloop-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-usage-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: closedloop.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 12:45:42 2027 GMT
  host: www.closedloop.sh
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
- cert_expires: Jan 27 12:45:42 2027 GMT
  host: closedloop.sh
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
- cert_expires: Feb 26 18:02:43 2027 GMT
  host: mcp.closedloop.sh
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ClosedLoop AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClosedLoop AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ClosedLoop AI
provider_slug: closedloop
slug: closedloop-domain-security
source_filename: closedloop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.closedloop.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:45:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: closedloop.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:45:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.closedloop.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 18:02:43 2027 GMT\n  hsts: null\ndomains:\n- domain: closedloop.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/closedloop/security/closedloop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Product Intelligence
- Customer Feedback
- Voice of Customer
- Product Management
- AI Agents
- MCP
- SaaS Analytics
- A2A
- SCIM
- Product Discovery
---
