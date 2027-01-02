---
api_specs:
- filename: stotles-buyers-api-openapi.yml
  format: yaml
  label: Stotles Buyers API
  slug: stotles-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stotles/openapi/stotles-buyers-api-openapi.yml
- filename: stotles-frameworks-api-openapi.yml
  format: yaml
  label: Stotles Frameworks API
  slug: stotles-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stotles/openapi/stotles-frameworks-api-openapi.yml
- filename: stotles-notices-api-openapi.yml
  format: yaml
  label: Stotles Notices API
  slug: stotles-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stotles/openapi/stotles-notices-api-openapi.yml
- filename: stotles-suppliers-api-openapi.yml
  format: yaml
  label: Stotles Suppliers API
  slug: stotles-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stotles/openapi/stotles-suppliers-api-openapi.yml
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
  domain: stotles.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: www.stotles.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 29 01:08:59 2027 GMT
  host: api.stotles.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stotles Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stotles, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stotles
provider_slug: stotles
slug: stotles-domain-security
source_filename: stotles-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stotles.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stotles.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 01:08:59 2027 GMT\n  hsts: null\ndomains:\n- domain: stotles.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/stotles/security/stotles-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Procurement
- Public Sector
- Government
- Tenders
- Sales Intelligence
- B2G
- Market Intelligence
- OpenAPI
- MCP
- Agent-Native
- Contract Awards
- Framework Agreements
- CPV
- United Kingdom
- Ireland
- GovTech
---
