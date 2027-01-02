---
api_specs:
- filename: vertical-insure-customer-api-openapi.yml
  format: yaml
  label: Vertical Insure Customer API
  slug: vertical-insure-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-customer-api-openapi.yml
- filename: vertical-insure-document-signatures-api-openapi.yml
  format: yaml
  label: Vertical Insure Document Signatures API
  slug: vertical-insure-document-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-document-signatures-api-openapi.yml
- filename: vertical-insure-events-api-openapi.yml
  format: yaml
  label: Vertical Insure Events API
  slug: vertical-insure-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-events-api-openapi.yml
- filename: vertical-insure-partner-api-openapi.yml
  format: yaml
  label: Vertical Insure Partner API
  slug: vertical-insure-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-partner-api-openapi.yml
- filename: vertical-insure-policies-api-openapi.yml
  format: yaml
  label: Vertical Insure Policies API
  slug: vertical-insure-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-policies-api-openapi.yml
- filename: vertical-insure-products-api-openapi.yml
  format: yaml
  label: Vertical Insure Products API
  slug: vertical-insure-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-products-api-openapi.yml
- filename: vertical-insure-purchase-bind-policies-api-openapi.yml
  format: yaml
  label: Vertical Insure Purchase & Bind Policies API
  slug: vertical-insure-purchase-bind-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-purchase-bind-policies-api-openapi.yml
- filename: vertical-insure-quotes-api-openapi.yml
  format: yaml
  label: Vertical Insure Quotes API
  slug: vertical-insure-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-quotes-api-openapi.yml
- filename: vertical-insure-reports-api-openapi.yml
  format: yaml
  label: Vertical Insure Reports API
  slug: vertical-insure-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-reports-api-openapi.yml
- filename: vertical-insure-room-block-protection-api-openapi.yml
  format: yaml
  label: Vertical Insure Room Block Protection API
  slug: vertical-insure-room-block-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-room-block-protection-api-openapi.yml
- filename: vertical-insure-uploads-api-openapi.yml
  format: yaml
  label: Vertical Insure Uploads API
  slug: vertical-insure-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-uploads-api-openapi.yml
- filename: vertical-insure-webhooks-api-openapi.yml
  format: yaml
  label: Vertical Insure Webhooks API
  slug: vertical-insure-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verticalinsure.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 22 20:05:03 2027 GMT
  host: verticalinsure.com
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
name: Vertical Insure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vertical Insure, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vertical Insure
provider_slug: vertical-insure
slug: vertical-insure-domain-security
source_filename: vertical-insure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verticalinsure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 20:05:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: verticalinsure.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vertical-insure/security/vertical-insure-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Embedded Insurance
- Insurtech
- Vertical SaaS
- Payments
- Webhook
---
