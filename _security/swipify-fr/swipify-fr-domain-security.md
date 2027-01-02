---
api_specs:
- filename: swipify-fr-brands-api-openapi.yml
  format: yaml
  label: SWIPIFY Brands API
  slug: swipify-fr-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-brands-api-openapi.yml
- filename: swipify-fr-catalog-api-openapi.yml
  format: yaml
  label: SWIPIFY Catalog API
  slug: swipify-fr-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-catalog-api-openapi.yml
- filename: swipify-fr-clients-api-openapi.yml
  format: yaml
  label: SWIPIFY Clients API
  slug: swipify-fr-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-clients-api-openapi.yml
- filename: swipify-fr-compliance-api-openapi.yml
  format: yaml
  label: SWIPIFY Compliance API
  slug: swipify-fr-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-compliance-api-openapi.yml
- filename: swipify-fr-creditnotes-api-openapi.yml
  format: yaml
  label: SWIPIFY Credit Notes API
  slug: swipify-fr-creditnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-creditnotes-api-openapi.yml
- filename: swipify-fr-inbox-api-openapi.yml
  format: yaml
  label: SWIPIFY Inbox API
  slug: swipify-fr-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-inbox-api-openapi.yml
- filename: swipify-fr-invoices-api-openapi.yml
  format: yaml
  label: SWIPIFY Invoices API
  slug: swipify-fr-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-invoices-api-openapi.yml
- filename: swipify-fr-meta-api-openapi.yml
  format: yaml
  label: SWIPIFY Meta API
  slug: swipify-fr-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-meta-api-openapi.yml
- filename: swipify-fr-projects-api-openapi.yml
  format: yaml
  label: SWIPIFY Projects API
  slug: swipify-fr-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-projects-api-openapi.yml
- filename: swipify-fr-quotes-api-openapi.yml
  format: yaml
  label: SWIPIFY Quotes API
  slug: swipify-fr-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-quotes-api-openapi.yml
- filename: swipify-fr-recurringinvoices-api-openapi.yml
  format: yaml
  label: SWIPIFY Recurring Invoices API
  slug: swipify-fr-recurringinvoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-recurringinvoices-api-openapi.yml
- filename: swipify-fr-showcase-api-openapi.yml
  format: yaml
  label: SWIPIFY Showcase API
  slug: swipify-fr-showcase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-showcase-api-openapi.yml
- filename: swipify-fr-stats-api-openapi.yml
  format: yaml
  label: SWIPIFY Stats API
  slug: swipify-fr-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-stats-api-openapi.yml
- filename: swipify-fr-tasks-api-openapi.yml
  format: yaml
  label: SWIPIFY Tasks API
  slug: swipify-fr-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-tasks-api-openapi.yml
- filename: swipify-fr-webhooks-api-openapi.yml
  format: yaml
  label: SWIPIFY Webhooks API
  slug: swipify-fr-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swipify.fr
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 22 12:14:55 2027 GMT
  host: swipify.fr
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 00:07:36 2027 GMT
  host: docs.swipify.fr
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: api.swipify.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SWIPIFY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SWIPIFY, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SWIPIFY
provider_slug: swipify-fr
slug: swipify-fr-domain-security
source_filename: swipify-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swipify.fr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:14:55 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.swipify.fr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:07:36 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.swipify.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: swipify.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swipify-fr/security/swipify-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
