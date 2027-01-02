---
api_specs:
- filename: treasuryspring-calendar-api-openapi.yml
  format: yaml
  label: TreasurySpring Calendar API
  slug: treasuryspring-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-calendar-api-openapi.yml
- filename: treasuryspring-cells-api-openapi.yml
  format: yaml
  label: TreasurySpring Cells API
  slug: treasuryspring-cells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-cells-api-openapi.yml
- filename: treasuryspring-entities-api-openapi.yml
  format: yaml
  label: TreasurySpring Entities API
  slug: treasuryspring-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-entities-api-openapi.yml
- filename: treasuryspring-event-checkpoints-api-openapi.yml
  format: yaml
  label: TreasurySpring Event Checkpoints API
  slug: treasuryspring-event-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-event-checkpoints-api-openapi.yml
- filename: treasuryspring-events-api-openapi.yml
  format: yaml
  label: TreasurySpring Events API
  slug: treasuryspring-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-events-api-openapi.yml
- filename: treasuryspring-holdings-api-openapi.yml
  format: yaml
  label: TreasurySpring Holdings API
  slug: treasuryspring-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-holdings-api-openapi.yml
- filename: treasuryspring-indications-api-openapi.yml
  format: yaml
  label: TreasurySpring Indications API
  slug: treasuryspring-indications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-indications-api-openapi.yml
- filename: treasuryspring-obligor-exposure-api-openapi.yml
  format: yaml
  label: TreasurySpring Obligor Exposure API
  slug: treasuryspring-obligor-exposure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-obligor-exposure-api-openapi.yml
- filename: treasuryspring-subscriptions-api-openapi.yml
  format: yaml
  label: TreasurySpring Subscriptions API
  slug: treasuryspring-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-subscriptions-api-openapi.yml
- filename: treasuryspring-tasks-api-openapi.yml
  format: yaml
  label: TreasurySpring Tasks API
  slug: treasuryspring-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-tasks-api-openapi.yml
- filename: treasuryspring-webhooks-api-openapi.yml
  format: yaml
  label: TreasurySpring Webhooks API
  slug: treasuryspring-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-webhooks-api-openapi.yml
- filename: treasuryspring-oauth-api-openapi.yml
  format: yaml
  label: TreasurySpring O Auth API
  slug: treasuryspring-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-oauth-api-openapi.yml
- filename: treasuryspring-health-check-api-openapi.yml
  format: yaml
  label: TreasurySpring Health Check API
  slug: treasuryspring-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treasuryspring/openapi/treasuryspring-health-check-api-openapi.yml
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
  domain: treasuryspring.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Mar  8 19:52:44 2027 GMT
  host: www.treasuryspring.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun 22 15:39:46 2027 GMT
  host: docs.treasuryspring.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: api.treasuryspring.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TreasurySpring Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TreasurySpring, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TreasurySpring
provider_slug: treasuryspring
slug: treasuryspring-domain-security
source_filename: treasuryspring-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.treasuryspring.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 19:52:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.treasuryspring.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 15:39:46 2027 GMT\n  hsts: false\n- host: api.treasuryspring.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: treasuryspring.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/treasuryspring/security/treasuryspring-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Cash Management
- Treasury
- Investment
- Financial Services
- Fixed Term Funds
- Payments
- MCP
---
