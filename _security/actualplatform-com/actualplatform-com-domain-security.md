---
api_specs:
- filename: actualplatform-com-api-scan-api-openapi.yml
  format: yaml
  label: Actual Api Scan API
  slug: actualplatform-com-api-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-api-scan-api-openapi.yml
- filename: actualplatform-com-ereceipts-api-openapi.yml
  format: yaml
  label: Actual Ereceipts API
  slug: actualplatform-com-ereceipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-ereceipts-api-openapi.yml
- filename: actualplatform-com-health-api-openapi.yml
  format: yaml
  label: Actual Health API
  slug: actualplatform-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-health-api-openapi.yml
- filename: actualplatform-com-monetization-api-openapi.yml
  format: yaml
  label: Actual Monetization API
  slug: actualplatform-com-monetization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-monetization-api-openapi.yml
- filename: actualplatform-com-process-api-openapi.yml
  format: yaml
  label: Actual Process API
  slug: actualplatform-com-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-process-api-openapi.yml
- filename: actualplatform-com-product-lookup-api-openapi.yml
  format: yaml
  label: Actual Product Lookup API
  slug: actualplatform-com-product-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-product-lookup-api-openapi.yml
- filename: actualplatform-com-purchase-validation-api-openapi.yml
  format: yaml
  label: Actual Purchase Validation API
  slug: actualplatform-com-purchase-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-purchase-validation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: actualplatform.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Feb  4 07:18:15 2027 GMT
  host: actualplatform.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Actual Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Actual, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Actual
provider_slug: actualplatform-com
slug: actualplatform-com-domain-security
source_filename: actualplatform-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: actualplatform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:18:15 2027 GMT\n  hsts: false\ndomains:\n- domain: actualplatform.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/actualplatform-com/security/actualplatform-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Receipts
- Receipt Scanning
- OCR
- Purchase Data
- Product Intelligence
- Promotions
- Loyalty
- E-Receipts
- Consumer Data
---
