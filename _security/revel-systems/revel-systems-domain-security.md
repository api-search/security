---
api_specs:
- filename: revel-webhooks-asyncapi.yml
  format: yaml
  label: Revel Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/revel-systems/asyncapi/revel-webhooks-asyncapi.yml
- filename: revel-systems-customers-api-openapi.yml
  format: yaml
  label: Revel Systems Customers API
  slug: revel-systems-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revel-systems/openapi/revel-systems-customers-api-openapi.yml
- filename: revel-systems-establishments-api-openapi.yml
  format: yaml
  label: Revel Systems Establishments API
  slug: revel-systems-establishments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revel-systems/openapi/revel-systems-establishments-api-openapi.yml
- filename: revel-systems-orders-api-openapi.yml
  format: yaml
  label: Revel Systems Orders API
  slug: revel-systems-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revel-systems/openapi/revel-systems-orders-api-openapi.yml
- filename: revel-systems-products-api-openapi.yml
  format: yaml
  label: Revel Systems Products API
  slug: revel-systems-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revel-systems/openapi/revel-systems-products-api-openapi.yml
- filename: revel-systems-scheduling-api-openapi.yml
  format: yaml
  label: Revel Systems Scheduling API
  slug: revel-systems-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revel-systems/openapi/revel-systems-scheduling-api-openapi.yml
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
  domain: revelsystems.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: revelup.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: revelsystems.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: developer.revelsystems.com
  hsts: true
  hsts_max_age: 31536000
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
- host: yoursubdomain.revelup.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Revel Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revel Systems, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Revel Systems
provider_slug: revel-systems
slug: revel-systems-domain-security
source_filename: revel-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revelsystems.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\n- host: developer.revelsystems.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: yoursubdomain.revelup.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: revelsystems.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n \
  \   published: false\n- domain: revelup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revel-systems/security/revel-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Point-of-Sale
- Restaurant
- Retail
- iPad
---
