---
api_specs:
- filename: atlar-accounts-api-openapi.yml
  format: yaml
  label: Atlar Accounts API
  slug: atlar-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-accounts-api-openapi.yml
- filename: atlar-audit-logs-api-openapi.yml
  format: yaml
  label: Atlar Audit logs API
  slug: atlar-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-audit-logs-api-openapi.yml
- filename: atlar-connections-api-openapi.yml
  format: yaml
  label: Atlar Connections API
  slug: atlar-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-connections-api-openapi.yml
- filename: atlar-counterparties-api-openapi.yml
  format: yaml
  label: Atlar Counterparties API
  slug: atlar-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-counterparties-api-openapi.yml
- filename: atlar-credit-transfers-api-openapi.yml
  format: yaml
  label: Atlar Credit Transfers API
  slug: atlar-credit-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-credit-transfers-api-openapi.yml
- filename: atlar-direct-debits-api-openapi.yml
  format: yaml
  label: Atlar Direct Debits API
  slug: atlar-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-direct-debits-api-openapi.yml
- filename: atlar-documents-api-openapi.yml
  format: yaml
  label: Atlar Documents API
  slug: atlar-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-documents-api-openapi.yml
- filename: atlar-entities-api-openapi.yml
  format: yaml
  label: Atlar Entities API
  slug: atlar-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-entities-api-openapi.yml
- filename: atlar-events-webhooks-api-openapi.yml
  format: yaml
  label: Atlar Events (webhooks) API
  slug: atlar-events-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-events-webhooks-api-openapi.yml
- filename: atlar-external-accounts-api-openapi.yml
  format: yaml
  label: Atlar External Accounts API
  slug: atlar-external-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-external-accounts-api-openapi.yml
- filename: atlar-forecasted-transactions-api-openapi.yml
  format: yaml
  label: Atlar Forecasted Transactions API
  slug: atlar-forecasted-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-forecasted-transactions-api-openapi.yml
- filename: atlar-gl-accounts-api-openapi.yml
  format: yaml
  label: Atlar GL Accounts API
  slug: atlar-gl-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-gl-accounts-api-openapi.yml
- filename: atlar-gl-entities-api-openapi.yml
  format: yaml
  label: Atlar GL Entities API
  slug: atlar-gl-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-gl-entities-api-openapi.yml
- filename: atlar-investments-api-openapi.yml
  format: yaml
  label: Atlar Investments API
  slug: atlar-investments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-investments-api-openapi.yml
- filename: atlar-mandates-api-openapi.yml
  format: yaml
  label: Atlar Mandates API
  slug: atlar-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-mandates-api-openapi.yml
- filename: atlar-oauth-api-openapi.yml
  format: yaml
  label: Atlar OAuth API
  slug: atlar-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-oauth-api-openapi.yml
- filename: atlar-pending-transactions-api-openapi.yml
  format: yaml
  label: Atlar Pending Transactions API
  slug: atlar-pending-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-pending-transactions-api-openapi.yml
- filename: atlar-regulatory-reporting-api-openapi.yml
  format: yaml
  label: Atlar Regulatory Reporting API
  slug: atlar-regulatory-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-regulatory-reporting-api-openapi.yml
- filename: atlar-transactions-api-openapi.yml
  format: yaml
  label: Atlar Transactions API
  slug: atlar-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-transactions-api-openapi.yml
- filename: atlar-webhooks-api-openapi.yml
  format: yaml
  label: Atlar Webhooks API
  slug: atlar-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlar/openapi/atlar-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:security+caa@atlar.com"
  - 0 issue "amazon.com"
  - 0 issue "certainly.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: atlar.com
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
  - microsoft
  - openai
hosts:
- cert_expires: Mar  8 10:15:25 2027 GMT
  host: www.atlar.com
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
- cert_expires: Feb  1 20:45:10 2027 GMT
  host: docs.atlar.com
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
- cert_expires: Jun 29 00:14:17 2027 GMT
  host: api.atlar.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Atlar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atlar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Atlar
provider_slug: atlar
slug: atlar-domain-security
source_filename: atlar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atlar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:15:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.atlar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:45:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.atlar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:14:17 2027 GMT\n  hsts: null\ndomains:\n- domain: atlar.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:security+caa@atlar.com\"\
  \n  - 0 issue \"amazon.com\"\n  - 0 issue \"certainly.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atlar/security/atlar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Treasury
- Payments
- Banking
- Cash Management
- Financial Operations
- ERP Integration
---
