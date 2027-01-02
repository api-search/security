---
api_specs:
- filename: maesn-accounting-api-openapi.yml
  format: yaml
  label: Maesn Accounting API
  slug: maesn-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maesn/openapi/maesn-accounting-api-openapi.yml
- filename: maesn-auth-api-openapi.yml
  format: yaml
  label: Maesn Auth API
  slug: maesn-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maesn/openapi/maesn-auth-api-openapi.yml
- filename: maesn-tenants-api-openapi.yml
  format: yaml
  label: Maesn Tenants API
  slug: maesn-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maesn/openapi/maesn-tenants-api-openapi.yml
- filename: maesn-user-api-openapi.yml
  format: yaml
  label: Maesn User API
  slug: maesn-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maesn/openapi/maesn-user-api-openapi.yml
- filename: maesn-webhook-api-openapi.yml
  format: yaml
  label: Maesn Webhook API
  slug: maesn-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maesn/openapi/maesn-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: maesn.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: maesn.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: Jan 27 07:01:11 2027 GMT
  host: www.maesn.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 21:45:22 2027 GMT
  host: docs.maesn.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: api.maesn.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Maesn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maesn, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Maesn
provider_slug: maesn
slug: maesn-domain-security
source_filename: maesn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.maesn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:01:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.maesn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:45:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.maesn.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: maesn.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: maesn.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maesn/security/maesn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ERP
- Accounting
- Integration
- Software-as-a-Service
---
