---
api_specs:
- filename: carry1st-authentication-api-openapi.yml
  format: yaml
  label: Carry1st Authentication API
  slug: carry1st-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carry1st/openapi/carry1st-authentication-api-openapi.yml
- filename: carry1st-payment-methods-api-openapi.yml
  format: yaml
  label: Carry1st Payment Methods API
  slug: carry1st-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carry1st/openapi/carry1st-payment-methods-api-openapi.yml
- filename: carry1st-payments-api-openapi.yml
  format: yaml
  label: Carry1st Payments API
  slug: carry1st-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carry1st/openapi/carry1st-payments-api-openapi.yml
- filename: carry1st-refunds-api-openapi.yml
  format: yaml
  label: Carry1st Refunds API
  slug: carry1st-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carry1st/openapi/carry1st-refunds-api-openapi.yml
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
  domain: carry1st.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - slack
  - twilio
hosts:
- cert_expires: Jan 27 17:33:50 2027 GMT
  host: www.carry1st.com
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
- cert_expires: Feb  8 12:20:32 2027 GMT
  host: pay1st-docs.carry1st.com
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
- cert_expires: Jun 29 03:06:55 2027 GMT
  host: api-gateway.carry1st.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Carry1st Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Carry1st, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Carry1st
provider_slug: carry1st
slug: carry1st-domain-security
source_filename: carry1st-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.carry1st.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:33:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pay1st-docs.carry1st.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:20:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-gateway.carry1st.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 03:06:55 2027 GMT\n  hsts: null\ndomains:\n- domain: carry1st.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carry1st/security/carry1st-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Payment Gateway
- Fintech
- Gaming
- Mobile Games
- Africa
- Digital Commerce
- Merchant of Record
- Games Publishing
---
