---
api_specs:
- filename: paytm-payments-api-openapi.yml
  format: yaml
  label: Paytm Payments API
  slug: paytm-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytm/openapi/paytm-payments-api-openapi.yml
- filename: paytm-refunds-api-openapi.yml
  format: yaml
  label: Paytm Refunds API
  slug: paytm-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytm/openapi/paytm-refunds-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paytm.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "geotrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paytm.in
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: business.paytm.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: securegw.paytm.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: securegw-stage.paytm.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paytm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paytm, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Paytm
provider_slug: paytm
slug: paytm-domain-security
source_filename: paytm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: business.paytm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: null\n- host: securegw.paytm.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: null\n- host: securegw-stage.paytm.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: paytm.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: paytm.in\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"geotrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paytm/security/paytm-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Payment Gateway
- UPI
- Payouts
- Subscription
- Refunds
- Settlement
- QR
- EDC
- Fintech
- India
---
