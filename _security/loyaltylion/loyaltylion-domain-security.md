---
api_specs:
- filename: loyaltylion-activities-api-openapi.yml
  format: yaml
  label: LoyaltyLion Activities API
  slug: loyaltylion-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltylion/openapi/loyaltylion-activities-api-openapi.yml
- filename: loyaltylion-customers-api-openapi.yml
  format: yaml
  label: LoyaltyLion Customers API
  slug: loyaltylion-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltylion/openapi/loyaltylion-customers-api-openapi.yml
- filename: loyaltylion-points-api-openapi.yml
  format: yaml
  label: LoyaltyLion Points API
  slug: loyaltylion-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltylion/openapi/loyaltylion-points-api-openapi.yml
- filename: loyaltylion-redemptions-api-openapi.yml
  format: yaml
  label: LoyaltyLion Redemptions API
  slug: loyaltylion-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltylion/openapi/loyaltylion-redemptions-api-openapi.yml
- filename: loyaltylion-rewards-api-openapi.yml
  format: yaml
  label: LoyaltyLion Rewards API
  slug: loyaltylion-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltylion/openapi/loyaltylion-rewards-api-openapi.yml
- filename: loyaltylion-utility-api-openapi.yml
  format: yaml
  label: LoyaltyLion Utility API
  slug: loyaltylion-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltylion/openapi/loyaltylion-utility-api-openapi.yml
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
  domain: loyaltylion.com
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
  - facebook
  - google
  - hubspot
  - miro
  - notion
  - stripe
hosts:
- cert_expires: May 17 23:59:59 2027 GMT
  host: loyaltylion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 14:47:23 2027 GMT
  host: developers.loyaltylion.com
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
- cert_expires: Jul  1 00:21:24 2027 GMT
  host: api.loyaltylion.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LoyaltyLion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoyaltyLion, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LoyaltyLion
provider_slug: loyaltylion
slug: loyaltylion-domain-security
source_filename: loyaltylion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loyaltylion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.loyaltylion.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 14:47:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.loyaltylion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 00:21:24 2027 GMT\n  hsts: null\ndomains:\n- domain: loyaltylion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - miro\n  - notion\n  - stripe\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loyaltylion/security/loyaltylion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Loyalty
- Rewards
- E-Commerce
- Points
- Shopify
- Retention
- Loyalty & Incentives
---
