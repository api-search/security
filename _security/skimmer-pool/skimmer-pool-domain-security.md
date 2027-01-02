---
api_specs:
- filename: skimmer-pool-bodies-of-water-api-openapi.yml
  format: yaml
  label: Skimmer Bodies of Water API
  slug: skimmer-pool-bodies-of-water-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimmer-pool/openapi/skimmer-pool-bodies-of-water-api-openapi.yml
- filename: skimmer-pool-customers-api-openapi.yml
  format: yaml
  label: Skimmer Customers API
  slug: skimmer-pool-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimmer-pool/openapi/skimmer-pool-customers-api-openapi.yml
- filename: skimmer-pool-invoices-api-openapi.yml
  format: yaml
  label: Skimmer Invoices API
  slug: skimmer-pool-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimmer-pool/openapi/skimmer-pool-invoices-api-openapi.yml
- filename: skimmer-pool-products-api-openapi.yml
  format: yaml
  label: Skimmer Products API
  slug: skimmer-pool-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimmer-pool/openapi/skimmer-pool-products-api-openapi.yml
- filename: skimmer-pool-quotes-api-openapi.yml
  format: yaml
  label: Skimmer Quotes API
  slug: skimmer-pool-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimmer-pool/openapi/skimmer-pool-quotes-api-openapi.yml
- filename: skimmer-pool-routes-api-openapi.yml
  format: yaml
  label: Skimmer Routes API
  slug: skimmer-pool-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimmer-pool/openapi/skimmer-pool-routes-api-openapi.yml
- filename: skimmer-pool-service-locations-api-openapi.yml
  format: yaml
  label: Skimmer Service Locations API
  slug: skimmer-pool-service-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimmer-pool/openapi/skimmer-pool-service-locations-api-openapi.yml
- filename: skimmer-pool-users-api-openapi.yml
  format: yaml
  label: Skimmer Users API
  slug: skimmer-pool-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimmer-pool/openapi/skimmer-pool-users-api-openapi.yml
- filename: skimmer-pool-work-orders-api-openapi.yml
  format: yaml
  label: Skimmer Work Orders API
  slug: skimmer-pool-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skimmer-pool/openapi/skimmer-pool-work-orders-api-openapi.yml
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
  domain: getskimmer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb  9 14:10:04 2027 GMT
  host: www.getskimmer.com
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
- cert_expires: Jan 30 13:06:30 2027 GMT
  host: devportal.getskimmer.com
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
- cert_expires: Jan 29 13:23:06 2027 GMT
  host: publicapi.getskimmer.com
  hsts: null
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
name: Skimmer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skimmer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Skimmer
provider_slug: skimmer-pool
slug: skimmer-pool-domain-security
source_filename: skimmer-pool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getskimmer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:10:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: devportal.getskimmer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 13:06:30 2027 GMT\n  hsts: false\n- host: publicapi.getskimmer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:23:06 2027 GMT\n  hsts: null\ndomains:\n- domain: getskimmer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skimmer-pool/security/skimmer-pool-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pool Service
- Field Service Management
- Pool Maintenance
- Scheduling
- Routes
- Work Orders
- Invoicing
- Vertical SaaS
---
