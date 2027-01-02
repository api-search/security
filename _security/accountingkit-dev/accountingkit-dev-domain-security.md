---
api_specs:
- filename: accountingkit-dev-attachments-api-openapi.yml
  format: yaml
  label: AccountingKit Attachments API
  slug: accountingkit-dev-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-attachments-api-openapi.yml
- filename: accountingkit-dev-authentication-api-openapi.yml
  format: yaml
  label: AccountingKit Authentication API
  slug: accountingkit-dev-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-authentication-api-openapi.yml
- filename: accountingkit-dev-automations-api-openapi.yml
  format: yaml
  label: AccountingKit Automations API
  slug: accountingkit-dev-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-automations-api-openapi.yml
- filename: accountingkit-dev-connections-api-openapi.yml
  format: yaml
  label: AccountingKit Connections API
  slug: accountingkit-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-connections-api-openapi.yml
- filename: accountingkit-dev-health-api-openapi.yml
  format: yaml
  label: AccountingKit Health API
  slug: accountingkit-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-health-api-openapi.yml
- filename: accountingkit-dev-mcp-api-openapi.yml
  format: yaml
  label: AccountingKit MCP API
  slug: accountingkit-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-mcp-api-openapi.yml
- filename: accountingkit-dev-operations-api-openapi.yml
  format: yaml
  label: AccountingKit Operations API
  slug: accountingkit-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-operations-api-openapi.yml
- filename: accountingkit-dev-provider-actions-api-openapi.yml
  format: yaml
  label: AccountingKit Provider Actions API
  slug: accountingkit-dev-provider-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-provider-actions-api-openapi.yml
- filename: accountingkit-dev-reports-api-openapi.yml
  format: yaml
  label: AccountingKit Reports API
  slug: accountingkit-dev-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-reports-api-openapi.yml
- filename: accountingkit-dev-resources-api-openapi.yml
  format: yaml
  label: AccountingKit Resources API
  slug: accountingkit-dev-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-resources-api-openapi.yml
- filename: accountingkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: AccountingKit Webhooks API
  slug: accountingkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      - h3
      target: accountingkit.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: accountingkit.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 14:28:02 2027 GMT
  host: accountingkit.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AccountingKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AccountingKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: AccountingKit
provider_slug: accountingkit-dev
slug: accountingkit-dev-domain-security
source_filename: accountingkit-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: accountingkit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:28:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: accountingkit.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: accountingkit.dev\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/accountingkit-dev/security/accountingkit-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Accounting
- Unified API
- Invoicing
- MCP
- Financial Data
- Integration
- Software-as-a-Service
---
