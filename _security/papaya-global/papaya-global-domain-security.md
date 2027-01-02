---
api_specs:
- filename: papaya-global-authentication-api-openapi.yml
  format: yaml
  label: Papaya Global Authentication API
  slug: papaya-global-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papaya-global/openapi/papaya-global-authentication-api-openapi.yml
- filename: papaya-global-beneficiaries-api-openapi.yml
  format: yaml
  label: Papaya Global Beneficiaries API
  slug: papaya-global-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papaya-global/openapi/papaya-global-beneficiaries-api-openapi.yml
- filename: papaya-global-groups-api-openapi.yml
  format: yaml
  label: Papaya Global Groups API
  slug: papaya-global-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papaya-global/openapi/papaya-global-groups-api-openapi.yml
- filename: papaya-global-payments-api-openapi.yml
  format: yaml
  label: Papaya Global Payments API
  slug: papaya-global-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papaya-global/openapi/papaya-global-payments-api-openapi.yml
- filename: papaya-global-wallets-api-openapi.yml
  format: yaml
  label: Papaya Global Wallets API
  slug: papaya-global-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papaya-global/openapi/papaya-global-wallets-api-openapi.yml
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
  domain: papayaglobal.com
  mta_sts: false
  mx: 1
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
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jun 20 07:09:17 2027 GMT
  host: www.papayaglobal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 19:45:59 2027 GMT
  host: docs.papayaglobal.com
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
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: api.papayaglobal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Papaya Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Papaya Global, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Papaya Global
provider_slug: papaya-global
slug: papaya-global-domain-security
source_filename: papaya-global-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.papayaglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 07:09:17 2027 GMT\n  hsts: null\n- host: docs.papayaglobal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:45:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.papayaglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: papayaglobal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/papaya-global/security/papaya-global-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payroll
- Global Workforce
- Human Resources
- Payments
- Employer of Record
- Contractor Management
- Compliance
- Cross-Border Payments
---
