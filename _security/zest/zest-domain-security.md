---
api_specs:
- filename: zest-authentication-api-openapi.yml
  format: yaml
  label: Zest Authentication API
  slug: zest-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zest/openapi/zest-authentication-api-openapi.yml
- filename: zest-contracts-api-openapi.yml
  format: yaml
  label: Zest Contracts API
  slug: zest-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zest/openapi/zest-contracts-api-openapi.yml
- filename: zest-investors-api-openapi.yml
  format: yaml
  label: Zest Investors API
  slug: zest-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zest/openapi/zest-investors-api-openapi.yml
- filename: zest-spv-requests-api-openapi.yml
  format: yaml
  label: Zest SPV Requests API
  slug: zest-spv-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zest/openapi/zest-spv-requests-api-openapi.yml
- filename: zest-subscription-forms-api-openapi.yml
  format: yaml
  label: Zest Subscription Forms API
  slug: zest-subscription-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zest/openapi/zest-subscription-forms-api-openapi.yml
- filename: zest-subscription-fundings-api-openapi.yml
  format: yaml
  label: Zest Subscription Fundings API
  slug: zest-subscription-fundings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zest/openapi/zest-subscription-fundings-api-openapi.yml
- filename: zest-subscriptions-api-openapi.yml
  format: yaml
  label: Zest Subscriptions API
  slug: zest-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zest/openapi/zest-subscriptions-api-openapi.yml
- filename: zest-system-api-openapi.yml
  format: yaml
  label: Zest System API
  slug: zest-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zest/openapi/zest-system-api-openapi.yml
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
  domain: zestequity.com
  mta_sts: false
  mx: 5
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
hosts:
- cert_expires: Feb  8 15:11:49 2027 GMT
  host: zestequity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 10:56:50 2027 GMT
  host: docs.zestequity.com
  hsts: true
  hsts_max_age: 63072000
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
- host: public-api.zestequity.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zest, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zest
provider_slug: zest
slug: zest-domain-security
source_filename: zest-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zestequity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:11:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.zestequity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:56:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: public-api.zestequity.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: zestequity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zest/security/zest-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SPV
- Private Markets
- Fintech
- Equity
- Investor
- Escrow
- SPaaS
- MENA
---
