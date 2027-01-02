---
api_specs:
- filename: bilt-default-payment-method-api-openapi.yml
  format: yaml
  label: BILT Default payment method API
  slug: bilt-default-payment-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bilt/openapi/bilt-default-payment-method-api-openapi.yml
- filename: bilt-headless-payments-api-openapi.yml
  format: yaml
  label: BILT Headless payments API
  slug: bilt-headless-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bilt/openapi/bilt-headless-payments-api-openapi.yml
- filename: bilt-one-time-payments-api-openapi.yml
  format: yaml
  label: BILT One-time payments API
  slug: bilt-one-time-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bilt/openapi/bilt-one-time-payments-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: bilt.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - slack
  - twilio
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: biltrewards.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - openai
  - slack
  - twilio
hosts:
- cert_expires: Feb 20 22:12:37 2027 GMT
  host: www.bilt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 09:32:32 2027 GMT
  host: developers.bilt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 06:34:59 2027 GMT
  host: partnerapi.biltrewards.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BILT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BILT, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BILT
provider_slug: bilt
slug: bilt-domain-security
source_filename: bilt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 22:12:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.bilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:32:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: partnerapi.biltrewards.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 06:34:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bilt.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: biltrewards.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bilt/security/bilt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fintech
- Loyalty
- Payments
- Rent Rewards
- Credit Cards
- Real Estate
---
