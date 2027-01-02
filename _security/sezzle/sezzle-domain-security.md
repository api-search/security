---
api_specs:
- filename: sezzle-bearer-authentication-api-openapi.yml
  format: yaml
  label: Sezzle Bearer Authentication API
  slug: sezzle-bearer-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sezzle/openapi/sezzle-bearer-authentication-api-openapi.yml
- filename: sezzle-customer-api-openapi.yml
  format: yaml
  label: Sezzle Customer API
  slug: sezzle-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sezzle/openapi/sezzle-customer-api-openapi.yml
- filename: sezzle-order-api-openapi.yml
  format: yaml
  label: Sezzle Order API
  slug: sezzle-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sezzle/openapi/sezzle-order-api-openapi.yml
- filename: sezzle-reports-api-openapi.yml
  format: yaml
  label: Sezzle Reports API
  slug: sezzle-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sezzle/openapi/sezzle-reports-api-openapi.yml
- filename: sezzle-session-api-openapi.yml
  format: yaml
  label: Sezzle Session API
  slug: sezzle-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sezzle/openapi/sezzle-session-api-openapi.yml
- filename: sezzle-token-api-openapi.yml
  format: yaml
  label: Sezzle Token API
  slug: sezzle-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sezzle/openapi/sezzle-token-api-openapi.yml
- filename: sezzle-webhooks-api-openapi.yml
  format: yaml
  label: Sezzle Webhooks API
  slug: sezzle-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sezzle/openapi/sezzle-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sezzle.com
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
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Jul  2 16:57:07 2027 GMT
  host: www.sezzle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 01:57:13 2027 GMT
  host: docs.sezzle.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:05:42 2027 GMT
  host: gateway.sezzle.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sezzle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sezzle, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sezzle
provider_slug: sezzle
slug: sezzle-domain-security
source_filename: sezzle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sezzle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 16:57:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sezzle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:57:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: gateway.sezzle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:05:42 2027 GMT\n  hsts: null\ndomains:\n- domain: sezzle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sezzle/security/sezzle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Buy Now Pay Later
- Payments
- Installments
- Fintech
- Merchant Integration
- Checkout
---
