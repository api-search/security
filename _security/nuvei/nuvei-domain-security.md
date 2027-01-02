---
api_specs:
- filename: nuvei-payments-api-openapi.yml
  format: yaml
  label: Nuvei Payments API
  slug: nuvei-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-payments-api-openapi.yml
- filename: nuvei-payouts-api-openapi.yml
  format: yaml
  label: Nuvei Payouts API
  slug: nuvei-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-payouts-api-openapi.yml
- filename: nuvei-user-payment-options-api-openapi.yml
  format: yaml
  label: Nuvei User Payment Options API
  slug: nuvei-user-payment-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-user-payment-options-api-openapi.yml
- filename: nuvei-dcc-api-openapi.yml
  format: yaml
  label: Nuvei DCC API
  slug: nuvei-dcc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-dcc-api-openapi.yml
- filename: nuvei-dmn-asyncapi.yml
  format: yaml
  label: Nuvei Direct Merchant Notifications (DMN)
  slug: nuvei-webhooks-dmn
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/nuvei/asyncapi/nuvei-dmn-asyncapi.yml
- filename: nuvei-financial-operations-api-openapi.yml
  format: yaml
  label: Nuvei Financial Operations API
  slug: nuvei-financial-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-financial-operations-api-openapi.yml
- filename: nuvei-merchant-api-openapi.yml
  format: yaml
  label: Nuvei Merchant API
  slug: nuvei-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-merchant-api-openapi.yml
- filename: nuvei-orders-api-openapi.yml
  format: yaml
  label: Nuvei Orders API
  slug: nuvei-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-orders-api-openapi.yml
- filename: nuvei-sessions-api-openapi.yml
  format: yaml
  label: Nuvei Sessions API
  slug: nuvei-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-sessions-api-openapi.yml
- filename: nuvei-status-api-openapi.yml
  format: yaml
  label: Nuvei Status API
  slug: nuvei-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-status-api-openapi.yml
- filename: nuvei-3-ds-api-openapi.yml
  format: yaml
  label: Nuvei 3 DS API
  slug: nuvei-3-ds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuvei/openapi/nuvei-3-ds-api-openapi.yml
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
  domain: nuvei.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - slack
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: safecharge.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - docusign
  - facebook
  - microsoft
hosts:
- cert_expires: Jan 24 21:41:26 2027 GMT
  host: nuvei.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 13:36:25 2027 GMT
  host: docs.nuvei.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: secure.safecharge.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nuvei Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nuvei, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nuvei
provider_slug: nuvei
slug: nuvei-domain-security
source_filename: nuvei-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nuvei.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:41:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nuvei.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 13:36:25 2027 GMT\n  hsts: false\n- host: secure.safecharge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: nuvei.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - slack\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: safecharge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - facebook\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nuvei/security/nuvei-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Processing
- Payment Gateway
- Acquiring
- Payouts
- Alternative Payment Methods
- Fraud Prevention
- Risk Management
- Currency Conversion
- iGaming
- E-Commerce
- Fintech
---
