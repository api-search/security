---
api_specs:
- filename: smile-io-activities-api-openapi.yml
  format: yaml
  label: Smile.io Activities API
  slug: smile-io-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-io/openapi/smile-io-activities-api-openapi.yml
- filename: smile-io-customer-identities-api-openapi.yml
  format: yaml
  label: Smile.io Customer Identities API
  slug: smile-io-customer-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-io/openapi/smile-io-customer-identities-api-openapi.yml
- filename: smile-io-customers-api-openapi.yml
  format: yaml
  label: Smile.io Customers API
  slug: smile-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-io/openapi/smile-io-customers-api-openapi.yml
- filename: smile-io-earning-rules-api-openapi.yml
  format: yaml
  label: Smile.io Earning Rules API
  slug: smile-io-earning-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-io/openapi/smile-io-earning-rules-api-openapi.yml
- filename: smile-io-points-products-api-openapi.yml
  format: yaml
  label: Smile.io Points Products API
  slug: smile-io-points-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-io/openapi/smile-io-points-products-api-openapi.yml
- filename: smile-io-points-settings-api-openapi.yml
  format: yaml
  label: Smile.io Points Settings API
  slug: smile-io-points-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-io/openapi/smile-io-points-settings-api-openapi.yml
- filename: smile-io-points-transactions-api-openapi.yml
  format: yaml
  label: Smile.io Points Transactions API
  slug: smile-io-points-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-io/openapi/smile-io-points-transactions-api-openapi.yml
- filename: smile-io-reward-fulfillments-api-openapi.yml
  format: yaml
  label: Smile.io Reward Fulfillments API
  slug: smile-io-reward-fulfillments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-io/openapi/smile-io-reward-fulfillments-api-openapi.yml
- filename: smile-io-vip-tiers-api-openapi.yml
  format: yaml
  label: Smile.io VIP Tiers API
  slug: smile-io-vip-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-io/openapi/smile-io-vip-tiers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@smile.io"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smile.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: smile.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 22:35:00 2027 GMT
  host: dev.smile.io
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
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: api.smile.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smile.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smile.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Smile.io
provider_slug: smile-io
slug: smile-io-domain-security
source_filename: smile-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smile.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.smile.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:35:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.smile.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: smile.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@smile.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n\
  \  - openai\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smile-io/security/smile-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Loyalty
- Rewards
- Referrals
- E-Commerce
- Points
- Customer Retention
- Shopify
- Loyalty & Incentives
---
