---
api_specs:
- filename: mileiq-groups-api-openapi.yml
  format: yaml
  label: MileIQ Groups API
  slug: mileiq-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mileiq/openapi/mileiq-groups-api-openapi.yml
- filename: mileiq-users-api-openapi.yml
  format: yaml
  label: MileIQ Users API
  slug: mileiq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mileiq/openapi/mileiq-users-api-openapi.yml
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
  domain: mileiq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - stripe
  - twilio
hosts:
- cert_expires: Feb 28 19:12:47 2027 GMT
  host: www.mileiq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 14:05:02 2027 GMT
  host: developer.mileiq.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 14:05:02 2027 GMT
  host: external-api.mileiq.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MileIQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MileIQ, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MileIQ
provider_slug: mileiq
slug: mileiq-domain-security
source_filename: mileiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mileiq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 19:12:47 2027 GMT\n  hsts: false\n- host: developer.mileiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 14:05:02 2027 GMT\n  hsts: false\n- host: external-api.mileiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 14:05:02 2027 GMT\n  hsts: null\ndomains:\n- domain: mileiq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mileiq/security/mileiq-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Consumer
- Mileage Tracking
- Expense Management
- Transportation
- Tax
- Accounting
- Location
- Fleet Management
---
