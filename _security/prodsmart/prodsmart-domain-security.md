---
api_specs:
- filename: prodsmart-authorization-api-openapi.yml
  format: yaml
  label: Prodsmart Authorization API
  slug: prodsmart-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-authorization-api-openapi.yml
- filename: prodsmart-changes-feed-api-openapi.yml
  format: yaml
  label: Prodsmart Changes Feed API
  slug: prodsmart-changes-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-changes-feed-api-openapi.yml
- filename: prodsmart-clients-api-openapi.yml
  format: yaml
  label: Prodsmart Clients API
  slug: prodsmart-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-clients-api-openapi.yml
- filename: prodsmart-downtime-api-openapi.yml
  format: yaml
  label: Prodsmart Downtime API
  slug: prodsmart-downtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-downtime-api-openapi.yml
- filename: prodsmart-inventory-api-openapi.yml
  format: yaml
  label: Prodsmart Inventory API
  slug: prodsmart-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-inventory-api-openapi.yml
- filename: prodsmart-machines-api-openapi.yml
  format: yaml
  label: Prodsmart Machines API
  slug: prodsmart-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-machines-api-openapi.yml
- filename: prodsmart-product-families-api-openapi.yml
  format: yaml
  label: Prodsmart Product Families API
  slug: prodsmart-product-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-product-families-api-openapi.yml
- filename: prodsmart-production-orders-api-openapi.yml
  format: yaml
  label: Prodsmart Production Orders API
  slug: prodsmart-production-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-production-orders-api-openapi.yml
- filename: prodsmart-productions-api-openapi.yml
  format: yaml
  label: Prodsmart Productions API
  slug: prodsmart-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-productions-api-openapi.yml
- filename: prodsmart-products-api-openapi.yml
  format: yaml
  label: Prodsmart Products API
  slug: prodsmart-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-products-api-openapi.yml
- filename: prodsmart-punch-clock-api-openapi.yml
  format: yaml
  label: Prodsmart Punch Clock API
  slug: prodsmart-punch-clock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-punch-clock-api-openapi.yml
- filename: prodsmart-purchase-orders-api-openapi.yml
  format: yaml
  label: Prodsmart Purchase Orders API
  slug: prodsmart-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-purchase-orders-api-openapi.yml
- filename: prodsmart-reports-api-openapi.yml
  format: yaml
  label: Prodsmart Reports API
  slug: prodsmart-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-reports-api-openapi.yml
- filename: prodsmart-sales-orders-api-openapi.yml
  format: yaml
  label: Prodsmart Sales Orders API
  slug: prodsmart-sales-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-sales-orders-api-openapi.yml
- filename: prodsmart-suppliers-api-openapi.yml
  format: yaml
  label: Prodsmart Suppliers API
  slug: prodsmart-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-suppliers-api-openapi.yml
- filename: prodsmart-task-durations-api-openapi.yml
  format: yaml
  label: Prodsmart Task Durations API
  slug: prodsmart-task-durations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodsmart/openapi/prodsmart-task-durations-api-openapi.yml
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
  domain: prodsmart.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: autodesk.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: prodsmart.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 19 23:59:59 2027 GMT
  host: fusionoperations.autodesk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Prodsmart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prodsmart, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Prodsmart
provider_slug: prodsmart
slug: prodsmart-domain-security
source_filename: prodsmart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prodsmart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\n- host: fusionoperations.autodesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prodsmart.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: autodesk.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n\
  \  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prodsmart/security/prodsmart-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Company
- Manufacturing
- Manufacturing Execution System
- Production Management
- Inventory
- Shop Floor
- Autodesk
- Industry 4.0
---
