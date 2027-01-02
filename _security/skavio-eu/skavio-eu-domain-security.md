---
api_specs:
- filename: skavio-eu-batch-processing-api-openapi.yml
  format: yaml
  label: skavio-eu Batch processing API
  slug: skavio-eu-batch-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-batch-processing-api-openapi.yml
- filename: skavio-eu-billing-api-openapi.yml
  format: yaml
  label: skavio-eu Billing API
  slug: skavio-eu-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-billing-api-openapi.yml
- filename: skavio-eu-bulk-manifests-api-openapi.yml
  format: yaml
  label: skavio-eu Bulk manifests API
  slug: skavio-eu-bulk-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-bulk-manifests-api-openapi.yml
- filename: skavio-eu-contacts-api-openapi.yml
  format: yaml
  label: skavio-eu Contacts API
  slug: skavio-eu-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-contacts-api-openapi.yml
- filename: skavio-eu-events-api-openapi.yml
  format: yaml
  label: skavio-eu Events API
  slug: skavio-eu-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-events-api-openapi.yml
- filename: skavio-eu-flow-api-openapi.yml
  format: yaml
  label: skavio-eu Flow API
  slug: skavio-eu-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-flow-api-openapi.yml
- filename: skavio-eu-invoices-api-openapi.yml
  format: yaml
  label: skavio-eu Invoices API
  slug: skavio-eu-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-invoices-api-openapi.yml
- filename: skavio-eu-me-api-openapi.yml
  format: yaml
  label: skavio-eu Me API
  slug: skavio-eu-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-me-api-openapi.yml
- filename: skavio-eu-operational-notifications-api-openapi.yml
  format: yaml
  label: skavio-eu Operational notifications API
  slug: skavio-eu-operational-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-operational-notifications-api-openapi.yml
- filename: skavio-eu-paid-web-data-api-openapi.yml
  format: yaml
  label: skavio-eu paid web data API
  slug: skavio-eu-paid-web-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-paid-web-data-api-openapi.yml
- filename: skavio-eu-requests-api-openapi.yml
  format: yaml
  label: skavio-eu Requests API
  slug: skavio-eu-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-requests-api-openapi.yml
- filename: skavio-eu-skavio-accounting-api-openapi.yml
  format: yaml
  label: skavio-eu Skavio Accounting API
  slug: skavio-eu-skavio-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-skavio-accounting-api-openapi.yml
- filename: skavio-eu-skavio-processing-api-api-openapi.yml
  format: yaml
  label: skavio-eu Skavio processing API
  slug: skavio-eu-skavio-processing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-skavio-processing-api-api-openapi.yml
- filename: skavio-eu-usdc-payment-verification-api-openapi.yml
  format: yaml
  label: skavio-eu USDC payment verification API
  slug: skavio-eu-usdc-payment-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-usdc-payment-verification-api-openapi.yml
- filename: skavio-eu-webhooks-api-openapi.yml
  format: yaml
  label: skavio-eu Webhooks API
  slug: skavio-eu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-webhooks-api-openapi.yml
- filename: skavio-eu-workflow-pipelines-api-openapi.yml
  format: yaml
  label: skavio-eu Workflow pipelines API
  slug: skavio-eu-workflow-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-workflow-pipelines-api-openapi.yml
- filename: skavio-eu-x402-api-openapi.yml
  format: yaml
  label: skavio-eu X402 API
  slug: skavio-eu-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skavio-eu/openapi/skavio-eu-x402-api-openapi.yml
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
  domain: skavio.eu
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getskavio.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 03:53:21 2027 GMT
  host: skavio.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 20:07:51 2027 GMT
  host: getskavio.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  9 14:53:24 2027 GMT
  host: www.skavio.eu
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
name: skavio-eu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for skavio-eu, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: skavio-eu
provider_slug: skavio-eu
slug: skavio-eu-domain-security
source_filename: skavio-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skavio.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:53:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: getskavio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:07:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.skavio.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:53:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: skavio.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getskavio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skavio-eu/security/skavio-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Tools
- Document Processing
- Invoice Automation
- Audio Transcription
- Payments
---
