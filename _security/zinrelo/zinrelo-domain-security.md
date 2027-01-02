---
api_specs:
- filename: zinrelo-events-api-openapi.yml
  format: yaml
  label: Zinrelo Events API
  slug: zinrelo-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinrelo/openapi/zinrelo-events-api-openapi.yml
- filename: zinrelo-members-api-openapi.yml
  format: yaml
  label: Zinrelo Members API
  slug: zinrelo-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinrelo/openapi/zinrelo-members-api-openapi.yml
- filename: zinrelo-points-api-openapi.yml
  format: yaml
  label: Zinrelo Points API
  slug: zinrelo-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinrelo/openapi/zinrelo-points-api-openapi.yml
- filename: zinrelo-redemptions-api-openapi.yml
  format: yaml
  label: Zinrelo Redemptions API
  slug: zinrelo-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinrelo/openapi/zinrelo-redemptions-api-openapi.yml
- filename: zinrelo-rewards-api-openapi.yml
  format: yaml
  label: Zinrelo Rewards API
  slug: zinrelo-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinrelo/openapi/zinrelo-rewards-api-openapi.yml
- filename: zinrelo-tiers-api-openapi.yml
  format: yaml
  label: Zinrelo Tiers API
  slug: zinrelo-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinrelo/openapi/zinrelo-tiers-api-openapi.yml
- filename: zinrelo-transactions-api-openapi.yml
  format: yaml
  label: Zinrelo Transactions API
  slug: zinrelo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinrelo/openapi/zinrelo-transactions-api-openapi.yml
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
  domain: zinrelo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Feb 14 02:53:40 2027 GMT
  host: www.zinrelo.com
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
- cert_expires: Jan 21 08:06:16 2027 GMT
  host: help.zinrelo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 08:06:16 2027 GMT
  host: api.zinrelo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zinrelo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zinrelo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zinrelo
provider_slug: zinrelo
slug: zinrelo-domain-security
source_filename: zinrelo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zinrelo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:53:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.zinrelo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:06:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zinrelo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:06:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zinrelo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - postman\n  - slack\n\
  \  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zinrelo/security/zinrelo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Loyalty
- Rewards
- Points
- Customer Retention
- E-Commerce
- Software-as-a-Service
- Loyalty & Incentives
---
