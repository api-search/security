---
api_specs:
- filename: guusto-account-budget-api-openapi.yml
  format: yaml
  label: Guusto Account Budget API
  slug: guusto-account-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guusto/openapi/guusto-account-budget-api-openapi.yml
- filename: guusto-order-gift-api-openapi.yml
  format: yaml
  label: Guusto Order Gift API
  slug: guusto-order-gift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guusto/openapi/guusto-order-gift-api-openapi.yml
- filename: guusto-reports-api-openapi.yml
  format: yaml
  label: Guusto Reports API
  slug: guusto-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guusto/openapi/guusto-reports-api-openapi.yml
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
  domain: guusto.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 03:38:44 2027 GMT
  host: guusto.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 10:12:56 2027 GMT
  host: docs.guusto.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 17:49:34 2027 GMT
  host: api.guusto.com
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
name: Guusto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Guusto, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Guusto
provider_slug: guusto
slug: guusto-domain-security
source_filename: guusto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: guusto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:38:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.guusto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:12:56 2027 GMT\n  hsts: false\n- host: api.guusto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 17:49:34 2027 GMT\n  hsts: null\ndomains:\n- domain: guusto.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/guusto/security/guusto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Employee Recognition
- Rewards
- Gifting
- Gift Cards
- Human Resources
- Rewards and Recognition
- Loyalty & Incentives
---
