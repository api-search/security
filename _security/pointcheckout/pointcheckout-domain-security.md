---
api_specs:
- filename: pointcheckout-branches-api-openapi.yml
  format: yaml
  label: PointCheckout Branches API
  slug: pointcheckout-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pointcheckout/openapi/pointcheckout-branches-api-openapi.yml
- filename: pointcheckout-checkout-api-openapi.yml
  format: yaml
  label: PointCheckout Checkout API
  slug: pointcheckout-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pointcheckout/openapi/pointcheckout-checkout-api-openapi.yml
- filename: pointcheckout-customer-subscription-api-openapi.yml
  format: yaml
  label: PointCheckout Customer subscription API
  slug: pointcheckout-customer-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pointcheckout/openapi/pointcheckout-customer-subscription-api-openapi.yml
- filename: pointcheckout-webhooks-api-openapi.yml
  format: yaml
  label: PointCheckout Webhooks API
  slug: pointcheckout-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pointcheckout/openapi/pointcheckout-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pointcheckout.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paymennt.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- host: pointcheckout.com
  https: false
  https_record:
    present: false
- cert_expires: Jan 21 23:16:50 2027 GMT
  host: docs.pointcheckout.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: api.paymennt.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PointCheckout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PointCheckout, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PointCheckout
provider_slug: pointcheckout
slug: pointcheckout-domain-security
source_filename: pointcheckout-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pointcheckout.com\n  https_record:\n    present: false\n  https: false\n- host: docs.pointcheckout.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:16:50 2027 GMT\n  hsts: false\n- host: api.paymennt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: pointcheckout.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: paymennt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  -\
  \ facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pointcheckout/security/pointcheckout-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- Checkout
- Subscription
- Rewards
- Loyalty
- Webhook
- MENA
- E-Commerce
---
