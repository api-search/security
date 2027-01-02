---
api_specs:
- filename: mercura-accessories-api-openapi.yml
  format: yaml
  label: Mercura Accessories API
  slug: mercura-accessories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-accessories-api-openapi.yml
- filename: mercura-alternatives-api-openapi.yml
  format: yaml
  label: Mercura Alternatives API
  slug: mercura-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-alternatives-api-openapi.yml
- filename: mercura-articles-api-openapi.yml
  format: yaml
  label: Mercura Articles API
  slug: mercura-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-articles-api-openapi.yml
- filename: mercura-contacts-api-openapi.yml
  format: yaml
  label: Mercura Contacts API
  slug: mercura-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-contacts-api-openapi.yml
- filename: mercura-custom-fields-api-openapi.yml
  format: yaml
  label: Mercura Custom Fields API
  slug: mercura-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-custom-fields-api-openapi.yml
- filename: mercura-customer-article-numbers-api-openapi.yml
  format: yaml
  label: Mercura Customer Article Numbers API
  slug: mercura-customer-article-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-customer-article-numbers-api-openapi.yml
- filename: mercura-customers-api-openapi.yml
  format: yaml
  label: Mercura Customers API
  slug: mercura-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-customers-api-openapi.yml
- filename: mercura-jobs-api-openapi.yml
  format: yaml
  label: Mercura Jobs API
  slug: mercura-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-jobs-api-openapi.yml
- filename: mercura-orders-api-openapi.yml
  format: yaml
  label: Mercura Orders API
  slug: mercura-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-orders-api-openapi.yml
- filename: mercura-projects-api-openapi.yml
  format: yaml
  label: Mercura Projects API
  slug: mercura-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-projects-api-openapi.yml
- filename: mercura-statistics-api-openapi.yml
  format: yaml
  label: Mercura Statistics API
  slug: mercura-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-statistics-api-openapi.yml
- filename: mercura-successors-api-openapi.yml
  format: yaml
  label: Mercura Successors API
  slug: mercura-successors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-successors-api-openapi.yml
- filename: mercura-supplier-requests-api-openapi.yml
  format: yaml
  label: Mercura Supplier Requests API
  slug: mercura-supplier-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-supplier-requests-api-openapi.yml
- filename: mercura-suppliers-api-openapi.yml
  format: yaml
  label: Mercura Suppliers API
  slug: mercura-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-suppliers-api-openapi.yml
- filename: mercura-tenders-api-openapi.yml
  format: yaml
  label: Mercura Tenders API
  slug: mercura-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-tenders-api-openapi.yml
- filename: mercura-unit-conversions-api-openapi.yml
  format: yaml
  label: Mercura Unit Conversions API
  slug: mercura-unit-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-unit-conversions-api-openapi.yml
- filename: mercura-uploads-api-openapi.yml
  format: yaml
  label: Mercura Uploads API
  slug: mercura-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-uploads-api-openapi.yml
- filename: mercura-users-api-openapi.yml
  format: yaml
  label: Mercura Users API
  slug: mercura-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-users-api-openapi.yml
- filename: mercura-webhooks-api-openapi.yml
  format: yaml
  label: Mercura Webhooks API
  slug: mercura-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mercura.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb  3 06:06:48 2027 GMT
  host: www.mercura.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mercura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mercura, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mercura
provider_slug: mercura
slug: mercura-domain-security
source_filename: mercura-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mercura.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:06:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mercura.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mercura/security/mercura-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quote Automation
- Order Processing
- Inside Sales
- ERP Integration
- Technical Wholesale
- Distributor
- Manufacturer
---
