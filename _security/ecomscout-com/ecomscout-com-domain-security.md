---
api_specs:
- filename: ecomscout-com-analytics-api-openapi.yml
  format: yaml
  label: EcomScout Analytics API
  slug: ecomscout-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomscout-com/openapi/ecomscout-com-analytics-api-openapi.yml
- filename: ecomscout-com-apps-api-openapi.yml
  format: yaml
  label: EcomScout Apps API
  slug: ecomscout-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomscout-com/openapi/ecomscout-com-apps-api-openapi.yml
- filename: ecomscout-com-audiences-api-openapi.yml
  format: yaml
  label: EcomScout Audiences API
  slug: ecomscout-com-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomscout-com/openapi/ecomscout-com-audiences-api-openapi.yml
- filename: ecomscout-com-changes-api-openapi.yml
  format: yaml
  label: EcomScout Changes API
  slug: ecomscout-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomscout-com/openapi/ecomscout-com-changes-api-openapi.yml
- filename: ecomscout-com-discovery-api-openapi.yml
  format: yaml
  label: EcomScout Discovery API
  slug: ecomscout-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomscout-com/openapi/ecomscout-com-discovery-api-openapi.yml
- filename: ecomscout-com-products-api-openapi.yml
  format: yaml
  label: EcomScout Products API
  slug: ecomscout-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomscout-com/openapi/ecomscout-com-products-api-openapi.yml
- filename: ecomscout-com-scrapes-api-openapi.yml
  format: yaml
  label: EcomScout Scrapes API
  slug: ecomscout-com-scrapes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomscout-com/openapi/ecomscout-com-scrapes-api-openapi.yml
- filename: ecomscout-com-signals-api-openapi.yml
  format: yaml
  label: EcomScout Signals API
  slug: ecomscout-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomscout-com/openapi/ecomscout-com-signals-api-openapi.yml
- filename: ecomscout-com-stores-api-openapi.yml
  format: yaml
  label: EcomScout Stores API
  slug: ecomscout-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecomscout-com/openapi/ecomscout-com-stores-api-openapi.yml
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
  domain: ecomscout.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 17:54:13 2027 GMT
  host: ecomscout.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 23:00:02 2027 GMT
  host: app.ecomscout.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 05:43:03 2027 GMT
  host: api.ecomscout.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EcomScout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EcomScout, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EcomScout
provider_slug: ecomscout-com
slug: ecomscout-com-domain-security
source_filename: ecomscout-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ecomscout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:54:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.ecomscout.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:00:02 2027 GMT\n  hsts: false\n- host: api.ecomscout.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 05:43:03 2027 GMT\n  hsts: false\ndomains:\n- domain: ecomscout.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecomscout-com/security/ecomscout-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Shopify
- Analytics
- E-Commerce
- Data
---
