---
api_specs:
- filename: primis-auth-api-openapi.yml
  format: yaml
  label: PRIMIS Auth API
  slug: primis-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-auth-api-openapi.yml
- filename: primis-billing-api-openapi.yml
  format: yaml
  label: PRIMIS Billing API
  slug: primis-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-billing-api-openapi.yml
- filename: primis-campaign-api-openapi.yml
  format: yaml
  label: PRIMIS Campaign API
  slug: primis-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-campaign-api-openapi.yml
- filename: primis-document-api-openapi.yml
  format: yaml
  label: PRIMIS Document API
  slug: primis-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-document-api-openapi.yml
- filename: primis-faq-api-openapi.yml
  format: yaml
  label: PRIMIS FAQ API
  slug: primis-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-faq-api-openapi.yml
- filename: primis-index-api-openapi.yml
  format: yaml
  label: PRIMIS Index API
  slug: primis-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-index-api-openapi.yml
- filename: primis-invitation-api-openapi.yml
  format: yaml
  label: PRIMIS Invitation API
  slug: primis-invitation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-invitation-api-openapi.yml
- filename: primis-order-api-openapi.yml
  format: yaml
  label: PRIMIS Order API
  slug: primis-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-order-api-openapi.yml
- filename: primis-product-api-openapi.yml
  format: yaml
  label: PRIMIS Product API
  slug: primis-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-product-api-openapi.yml
- filename: primis-retailer-api-openapi.yml
  format: yaml
  label: PRIMIS Retailer API
  slug: primis-retailer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-retailer-api-openapi.yml
- filename: primis-tracking-api-openapi.yml
  format: yaml
  label: PRIMIS Tracking API
  slug: primis-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-tracking-api-openapi.yml
- filename: primis-user-api-openapi.yml
  format: yaml
  label: PRIMIS User API
  slug: primis-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primis/openapi/primis-user-api-openapi.yml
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
  domain: primis.cx
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  6 00:12:22 2027 GMT
  host: primis.cx
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.primis.cx
  https: false
  https_record:
    present: false
- host: api.qa.primis.cx
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PRIMIS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PRIMIS, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PRIMIS
provider_slug: primis
slug: primis-domain-security
source_filename: primis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: primis.cx\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:12:22 2027 GMT\n  hsts: false\n- host: api.primis.cx\n  https_record:\n    present: false\n  https: false\n- host: api.qa.primis.cx\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: primis.cx\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/primis/security/primis-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- Logistics
- Shipping
- Returns
- Order Tracking
- Post-Purchase
- Customer Experience
- Fulfillment
---
