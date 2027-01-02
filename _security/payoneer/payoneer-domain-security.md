---
api_specs:
- filename: payoneer-mass-payout-api
  format: yaml
  label: Payoneer Mass Payout API
  slug: payoneer-mass-payout-api
  spec_type: Postman
  url: https://www.postman.com/payoneerdocs/payoneer-mass-payout-api/documentation/hr4ub7m/payoneer-mass-payout-api
- filename: payoneer-mass-payout-services-api
  format: yaml
  label: Payoneer Mass Payout & Services API
  slug: payoneer-mass-payout-services-api
  spec_type: Postman
  url: https://www.postman.com/payoneerdocs/payoneer-mass-payout-services-apis/collection/37opocf/payoneer-mass-payout-services-api
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: payoneer.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: www.payoneer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: api.payoneer.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 10:07:38 2027 GMT
  host: checkoutdocs.payoneer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Payoneer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Payoneer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Payoneer
provider_slug: payoneer
slug: payoneer-domain-security
source_filename: payoneer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.payoneer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: null\n- host: api.payoneer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: false\n- host: checkoutdocs.payoneer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 10:07:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: payoneer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payoneer/security/payoneer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payouts
- Cross-Border Payments
- Currency Conversion
- Marketplace Payments
- Fintech
- Financial Services
- Mass Payouts
- Checkout
- REST
---
