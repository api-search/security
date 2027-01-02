---
api_specs:
- filename: csg-customers-api-openapi.yml
  format: yaml
  label: CSG Systems Customers API
  slug: csg-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csg/openapi/csg-customers-api-openapi.yml
- filename: csg-payment-methods-api-openapi.yml
  format: yaml
  label: CSG Systems Payment Methods API
  slug: csg-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csg/openapi/csg-payment-methods-api-openapi.yml
- filename: csg-settlements-api-openapi.yml
  format: yaml
  label: CSG Systems Settlements API
  slug: csg-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csg/openapi/csg-settlements-api-openapi.yml
- filename: csg-transactions-api-openapi.yml
  format: yaml
  label: CSG Systems Transactions API
  slug: csg-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csg/openapi/csg-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - ;; connection timed out; no servers could be reached
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: csgi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: forte.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
  - postman
hosts:
- host: www.csgi.com
  https: false
  https_record:
    present: false
- cert_expires: Jan 29 23:10:29 2027 GMT
  host: www.forte.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 17:20:16 2027 GMT
  host: developers.forte.net
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CSG Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CSG Systems, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: CSG Systems
provider_slug: csg
slug: csg-domain-security
source_filename: csg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.csgi.com\n  https_record:\n    present: false\n  https: false\n- host: www.forte.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:10:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.forte.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:20:16 2027 GMT\n  hsts: false\ndomains:\n- domain: csgi.com\n  dnssec: true\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: forte.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/csg/security/csg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Billing
- Customer Engagement
- Payments
- Revenue Management
- Telecommunications
---
