---
api_specs:
- filename: atomic-fi-access-tokens-api-openapi.yml
  format: yaml
  label: Atomic Access Tokens API
  slug: atomic-fi-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomic-fi/openapi/atomic-fi-access-tokens-api-openapi.yml
- filename: atomic-fi-company-api-openapi.yml
  format: yaml
  label: Atomic Company API
  slug: atomic-fi-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomic-fi/openapi/atomic-fi-company-api-openapi.yml
- filename: atomic-fi-data-api-openapi.yml
  format: yaml
  label: Atomic Data API
  slug: atomic-fi-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomic-fi/openapi/atomic-fi-data-api-openapi.yml
- filename: atomic-fi-linked-accounts-api-openapi.yml
  format: yaml
  label: Atomic Linked Accounts API
  slug: atomic-fi-linked-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomic-fi/openapi/atomic-fi-linked-accounts-api-openapi.yml
- filename: atomic-fi-paylink-api-openapi.yml
  format: yaml
  label: Atomic PayLink API
  slug: atomic-fi-paylink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomic-fi/openapi/atomic-fi-paylink-api-openapi.yml
- filename: atomic-fi-secrets-api-openapi.yml
  format: yaml
  label: Atomic Secrets API
  slug: atomic-fi-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomic-fi/openapi/atomic-fi-secrets-api-openapi.yml
- filename: atomic-fi-tasks-api-openapi.yml
  format: yaml
  label: Atomic Tasks API
  slug: atomic-fi-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomic-fi/openapi/atomic-fi-tasks-api-openapi.yml
- filename: atomic-fi-users-api-openapi.yml
  format: yaml
  label: Atomic Users API
  slug: atomic-fi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomic-fi/openapi/atomic-fi-users-api-openapi.yml
- filename: atomic-fi-webhooks-api-openapi.yml
  format: yaml
  label: Atomic Webhooks API
  slug: atomic-fi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomic-fi/openapi/atomic-fi-webhooks-api-openapi.yml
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
  dnssec_validated: true
  domain: atomicfi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Jun 28 20:15:19 2027 GMT
  host: atomicfi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: docs.atomicfi.com
  hsts: false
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
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.atomicfi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Atomic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atomic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Atomic
provider_slug: atomic-fi
slug: atomic-fi-domain-security
source_filename: atomic-fi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atomicfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 20:15:19 2027 GMT\n  hsts: false\n- host: docs.atomicfi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: false\n- host: api.atomicfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: atomicfi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/atomic-fi/security/atomic-fi-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Fintech
- Payroll
- Direct Deposit
- Income Verification
- Employment Verification
- Financial Connectivity
- Embedded Finance
---
