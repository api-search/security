---
api_specs:
- filename: tamara-captures-api-openapi.yml
  format: yaml
  label: Tamara Captures API
  slug: tamara-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamara/openapi/tamara-captures-api-openapi.yml
- filename: tamara-channel-partner-webhooks-api-openapi.yml
  format: yaml
  label: Tamara Channel Partner Webhooks API
  slug: tamara-channel-partner-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamara/openapi/tamara-channel-partner-webhooks-api-openapi.yml
- filename: tamara-checkout-sessions-api-openapi.yml
  format: yaml
  label: Tamara Checkout Sessions API
  slug: tamara-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamara/openapi/tamara-checkout-sessions-api-openapi.yml
- filename: tamara-merchant-api-keys-api-openapi.yml
  format: yaml
  label: Tamara Merchant API Keys API
  slug: tamara-merchant-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamara/openapi/tamara-merchant-api-keys-api-openapi.yml
- filename: tamara-merchant-onboarding-api-openapi.yml
  format: yaml
  label: Tamara Merchant Onboarding API
  slug: tamara-merchant-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamara/openapi/tamara-merchant-onboarding-api-openapi.yml
- filename: tamara-refunds-api-openapi.yml
  format: yaml
  label: Tamara Refunds API
  slug: tamara-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamara/openapi/tamara-refunds-api-openapi.yml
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
  domain: tamara.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Jan 18 13:54:21 2027 GMT
  host: www.tamara.co
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 06:59:33 2027 GMT
  host: docs.tamara.co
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
- cert_expires: Mar 15 07:18:34 2027 GMT
  host: api.tamara.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tamara Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tamara, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Tamara
provider_slug: tamara
slug: tamara-domain-security
source_filename: tamara-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tamara.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 13:54:21 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.tamara.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:59:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tamara.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 07:18:34 2027 GMT\n  hsts: null\ndomains:\n- domain: tamara.co\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tamara/security/tamara-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Buy Now Pay Later
- Fintech
- Payments
- Checkout
- Shariah Compliant
- MENA
- Saudi Arabia
- United Arab Emirates
- Installments
- Pay Later
- Merchant Services
- Order
- Refunds
- Capture
- Webhook
- Disputes
- Channel Partners
- E-Commerce
- Point-of-Sale
---
