---
api_specs:
- filename: worders-customers-api-openapi.yml
  format: yaml
  label: Worders Customers API
  slug: worders-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worders/openapi/worders-customers-api-openapi.yml
- filename: worders-freelancers-api-openapi.yml
  format: yaml
  label: Worders Freelancers API
  slug: worders-freelancers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worders/openapi/worders-freelancers-api-openapi.yml
- filename: worders-invoices-api-openapi.yml
  format: yaml
  label: Worders Invoices API
  slug: worders-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worders/openapi/worders-invoices-api-openapi.yml
- filename: worders-orders-api-openapi.yml
  format: yaml
  label: Worders Orders API
  slug: worders-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worders/openapi/worders-orders-api-openapi.yml
- filename: worders-quotes-api-openapi.yml
  format: yaml
  label: Worders Quotes API
  slug: worders-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worders/openapi/worders-quotes-api-openapi.yml
- filename: worders-templates-api-openapi.yml
  format: yaml
  label: Worders Templates API
  slug: worders-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worders/openapi/worders-templates-api-openapi.yml
- filename: worders-purchase-orders-api-openapi.yml
  format: yaml
  label: Worders Purchase Orders API
  slug: worders-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worders/openapi/worders-purchase-orders-api-openapi.yml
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
  domain: worders.net
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 03:01:04 2027 GMT
  host: worders.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 06:29:38 2027 GMT
  host: api.worders.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Worders Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Worders, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Worders
provider_slug: worders
slug: worders-domain-security
source_filename: worders-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worders.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 03:01:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.worders.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 06:29:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: worders.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worders/security/worders-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Applicative Saas
- Localization
- Translation
- Culturalization
- Language Services
- Invoicing
---
