---
api_specs:
- filename: formance-auth-api-openapi.yml
  format: yaml
  label: Formance Auth API
  slug: formance-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formance/openapi/formance-auth-api-openapi.yml
- filename: formance-ledger-api-openapi.yml
  format: yaml
  label: Formance Ledger API
  slug: formance-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formance/openapi/formance-ledger-api-openapi.yml
- filename: formance-orchestration-api-openapi.yml
  format: yaml
  label: Formance Orchestration API
  slug: formance-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formance/openapi/formance-orchestration-api-openapi.yml
- filename: formance-payments-api-openapi.yml
  format: yaml
  label: Formance Payments API
  slug: formance-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formance/openapi/formance-payments-api-openapi.yml
- filename: formance-reconciliation-api-openapi.yml
  format: yaml
  label: Formance Reconciliation API
  slug: formance-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formance/openapi/formance-reconciliation-api-openapi.yml
- filename: formance-search-api-openapi.yml
  format: yaml
  label: Formance Search API
  slug: formance-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formance/openapi/formance-search-api-openapi.yml
- filename: formance-wallets-api-openapi.yml
  format: yaml
  label: Formance Wallets API
  slug: formance-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formance/openapi/formance-wallets-api-openapi.yml
- filename: formance-webhooks-api-openapi.yml
  format: yaml
  label: Formance Webhooks API
  slug: formance-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formance/openapi/formance-webhooks-api-openapi.yml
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
  domain: formance.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - notion
  - slack
hosts:
- cert_expires: Jan 29 14:29:27 2027 GMT
  host: www.formance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 00:22:00 2027 GMT
  host: docs.formance.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Formance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Formance, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Formance
provider_slug: formance
slug: formance-domain-security
source_filename: formance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.formance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:29:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.formance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 00:22:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: formance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formance/security/formance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Infrastructure
- Ledger
- Double-Entry
- Payments
- Orchestration
- Money Movement
- Open Source
- Fintech
---
