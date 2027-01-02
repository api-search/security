---
api_specs:
- filename: toys-r-us-acknowledgements-api-openapi.yml
  format: yaml
  label: Toys R Us Acknowledgements API
  slug: toys-r-us-acknowledgements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toys-r-us/openapi/toys-r-us-acknowledgements-api-openapi.yml
- filename: toys-r-us-invoices-api-openapi.yml
  format: yaml
  label: Toys R Us Invoices API
  slug: toys-r-us-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toys-r-us/openapi/toys-r-us-invoices-api-openapi.yml
- filename: toys-r-us-orders-api-openapi.yml
  format: yaml
  label: Toys R Us Orders API
  slug: toys-r-us-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toys-r-us/openapi/toys-r-us-orders-api-openapi.yml
- filename: toys-r-us-products-api-openapi.yml
  format: yaml
  label: Toys R Us Products API
  slug: toys-r-us-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toys-r-us/openapi/toys-r-us-products-api-openapi.yml
- filename: toys-r-us-shipments-api-openapi.yml
  format: yaml
  label: Toys R Us Shipments API
  slug: toys-r-us-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toys-r-us/openapi/toys-r-us-shipments-api-openapi.yml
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
  domain: toysrus.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: logicbroker.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - postman
hosts:
- cert_expires: Mar  1 14:05:29 2027 GMT
  host: www.toysrus.com
  hsts: true
  hsts_max_age: 7889238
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
- cert_expires: Jan 22 07:09:37 2027 GMT
  host: toysrus.logicbroker.com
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
- cert_expires: Jan 13 20:45:43 2027 GMT
  host: commerceapi.io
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
name: Toys R Us Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toys R Us, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Toys R Us
provider_slug: toys-r-us
slug: toys-r-us-domain-security
source_filename: toys-r-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.toysrus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:05:29 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: toysrus.logicbroker.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 07:09:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: commerceapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 20:45:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: toysrus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n\
  \  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: logicbroker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toys-r-us/security/toys-r-us-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commerce
- Dropship
- E-Commerce
- Retail
- Supply Chain
- Fortune 500
---
