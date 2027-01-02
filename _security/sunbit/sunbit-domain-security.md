---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sunbit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Mar 11 13:26:21 2027 GMT
  host: sunbit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 23:59:59 2027 GMT
  host: docs.sunbit.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 23:59:59 2027 GMT
  host: api.sunbit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sunbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sunbit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sunbit
provider_slug: sunbit
slug: sunbit-domain-security
source_filename: sunbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sunbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 13:26:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sunbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.sunbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sunbit.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sunbit/security/sunbit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Buy Now Pay Later
- Point of Sale Financing
- Consumer Lending
- Payments
- Fintech
- Checkout
- Merchant Onboarding
- Webhook
- Automotive
- Dental
- Veterinary
- Eyewear
- Healthcare Financing
- Embedded Finance
---
