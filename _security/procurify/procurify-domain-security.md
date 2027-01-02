---
api_specs:
- filename: procurify-account-codes-api-openapi.yml
  format: yaml
  label: Procurify Account Codes API
  slug: procurify-account-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-account-codes-api-openapi.yml
- filename: procurify-accounts-api-openapi.yml
  format: yaml
  label: Procurify Accounts API
  slug: procurify-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-accounts-api-openapi.yml
- filename: procurify-ap-api-openapi.yml
  format: yaml
  label: Procurify Ap API
  slug: procurify-ap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-ap-api-openapi.yml
- filename: procurify-catalog-api-openapi.yml
  format: yaml
  label: Procurify Catalog API
  slug: procurify-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-catalog-api-openapi.yml
- filename: procurify-currencies-api-openapi.yml
  format: yaml
  label: Procurify Currencies API
  slug: procurify-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-currencies-api-openapi.yml
- filename: procurify-custom-fields-api-openapi.yml
  format: yaml
  label: Procurify Custom Fields API
  slug: procurify-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-custom-fields-api-openapi.yml
- filename: procurify-departments-api-openapi.yml
  format: yaml
  label: Procurify Departments API
  slug: procurify-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-departments-api-openapi.yml
- filename: procurify-locations-api-openapi.yml
  format: yaml
  label: Procurify Locations API
  slug: procurify-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-locations-api-openapi.yml
- filename: procurify-order-items-api-openapi.yml
  format: yaml
  label: Procurify Order Items API
  slug: procurify-order-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-order-items-api-openapi.yml
- filename: procurify-permissions-api-openapi.yml
  format: yaml
  label: Procurify Permissions API
  slug: procurify-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-permissions-api-openapi.yml
- filename: procurify-public-api-openapi.yml
  format: yaml
  label: Procurify Public API
  slug: procurify-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-public-api-openapi.yml
- filename: procurify-purchase-orders-api-openapi.yml
  format: yaml
  label: Procurify Purchase Orders API
  slug: procurify-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-purchase-orders-api-openapi.yml
- filename: procurify-receipt-api-openapi.yml
  format: yaml
  label: Procurify Receipt API
  slug: procurify-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-receipt-api-openapi.yml
- filename: procurify-requisitions-api-openapi.yml
  format: yaml
  label: Procurify Requisitions API
  slug: procurify-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-requisitions-api-openapi.yml
- filename: procurify-users-api-openapi.yml
  format: yaml
  label: Procurify Users API
  slug: procurify-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-users-api-openapi.yml
- filename: procurify-vendors-api-openapi.yml
  format: yaml
  label: Procurify Vendors API
  slug: procurify-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-vendors-api-openapi.yml
- filename: procurify-oauth-api-openapi.yml
  format: yaml
  label: Procurify OAUTH API
  slug: procurify-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/procurify/openapi/procurify-oauth-api-openapi.yml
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
  domain: procurify.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - miro
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: www.procurify.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 17:16:23 2027 GMT
  host: developer.procurify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.procurify.com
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
name: Procurify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Procurify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Procurify
provider_slug: procurify
slug: procurify-domain-security
source_filename: procurify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.procurify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: false\n- host: developer.procurify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 17:16:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.procurify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: procurify.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - miro\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/procurify/security/procurify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Spend Management
- Procurement
- Purchase Orders
- Accounts Payable
- Vendor Management
- Budget Tracking
- Procure-to-Pay
- ERP Integration
---
