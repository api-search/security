---
api_specs:
- filename: orum-authentication-api-openapi.yml
  format: yaml
  label: Orum Authentication API
  slug: orum-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-authentication-api-openapi.yml
- filename: orum-balance-api-openapi.yml
  format: yaml
  label: Orum Balance API
  slug: orum-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-balance-api-openapi.yml
- filename: orum-book-transfers-api-openapi.yml
  format: yaml
  label: Orum Book Transfers API
  slug: orum-book-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-book-transfers-api-openapi.yml
- filename: orum-businesses-api-openapi.yml
  format: yaml
  label: Orum Businesses API
  slug: orum-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-businesses-api-openapi.yml
- filename: orum-cards-api-openapi.yml
  format: yaml
  label: Orum Cards API
  slug: orum-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-cards-api-openapi.yml
- filename: orum-configure-webhooks-api-openapi.yml
  format: yaml
  label: Orum Configure webhooks API
  slug: orum-configure-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-configure-webhooks-api-openapi.yml
- filename: orum-eligibility-api-openapi.yml
  format: yaml
  label: Orum Eligibility API
  slug: orum-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-eligibility-api-openapi.yml
- filename: orum-external-accounts-api-openapi.yml
  format: yaml
  label: Orum External Accounts API
  slug: orum-external-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-external-accounts-api-openapi.yml
- filename: orum-persons-api-openapi.yml
  format: yaml
  label: Orum Persons API
  slug: orum-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-persons-api-openapi.yml
- filename: orum-reports-api-openapi.yml
  format: yaml
  label: Orum Reports API
  slug: orum-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-reports-api-openapi.yml
- filename: orum-schedules-api-openapi.yml
  format: yaml
  label: Orum Schedules API
  slug: orum-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-schedules-api-openapi.yml
- filename: orum-secure-webhooks-api-openapi.yml
  format: yaml
  label: Orum Secure webhooks API
  slug: orum-secure-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-secure-webhooks-api-openapi.yml
- filename: orum-subledgers-api-openapi.yml
  format: yaml
  label: Orum Subledgers API
  slug: orum-subledgers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-subledgers-api-openapi.yml
- filename: orum-transfer-groups-api-openapi.yml
  format: yaml
  label: Orum Transfer Groups API
  slug: orum-transfer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-transfer-groups-api-openapi.yml
- filename: orum-transfers-api-openapi.yml
  format: yaml
  label: Orum Transfers API
  slug: orum-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-transfers-api-openapi.yml
- filename: orum-trigger-webhooks-api-openapi.yml
  format: yaml
  label: Orum Trigger webhooks API
  slug: orum-trigger-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-trigger-webhooks-api-openapi.yml
- filename: orum-verify-api-openapi.yml
  format: yaml
  label: Orum Verify API
  slug: orum-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orum/openapi/orum-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: orum.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 21 05:30:16 2027 GMT
  host: orum.io
  hsts: null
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
- cert_expires: Feb 21 05:30:16 2027 GMT
  host: docs.orum.io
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
- cert_expires: Feb 21 05:30:16 2027 GMT
  host: api.orum.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Orum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orum, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Orum
provider_slug: orum
slug: orum-domain-security
source_filename: orum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orum.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:30:16 2027 GMT\n  hsts: null\n- host: docs.orum.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:30:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.orum.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:30:16 2027 GMT\n  hsts: null\ndomains:\n- domain: orum.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n\
  \  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orum/security/orum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Payments
- Fintech
- Banking
- Instant Payments
- ACH
- Money Movement
- Bank Account Verification
---
