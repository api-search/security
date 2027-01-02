---
api_specs:
- filename: precoro-invoices-api-openapi.yml
  format: yaml
  label: Precoro Invoices API
  slug: precoro-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-invoices-api-openapi.yml
- filename: precoro-items-api-openapi.yml
  format: yaml
  label: Precoro Items API
  slug: precoro-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-items-api-openapi.yml
- filename: precoro-legalentities-api-openapi.yml
  format: yaml
  label: Precoro Legalentities API
  slug: precoro-legalentities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-legalentities-api-openapi.yml
- filename: precoro-locations-api-openapi.yml
  format: yaml
  label: Precoro Locations API
  slug: precoro-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-locations-api-openapi.yml
- filename: precoro-purchaseorders-api-openapi.yml
  format: yaml
  label: Precoro Purchaseorders API
  slug: precoro-purchaseorders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-purchaseorders-api-openapi.yml
- filename: precoro-purchaserequisitions-api-openapi.yml
  format: yaml
  label: Precoro Purchaserequisitions API
  slug: precoro-purchaserequisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-purchaserequisitions-api-openapi.yml
- filename: precoro-receipts-api-openapi.yml
  format: yaml
  label: Precoro Receipts API
  slug: precoro-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-receipts-api-openapi.yml
- filename: precoro-suppliers-api-openapi.yml
  format: yaml
  label: Precoro Suppliers API
  slug: precoro-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-suppliers-api-openapi.yml
- filename: precoro-taxes-api-openapi.yml
  format: yaml
  label: Precoro Taxes API
  slug: precoro-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-taxes-api-openapi.yml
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
  domain: precoro.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 23:39:35 2027 GMT
  host: www.precoro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 09:11:49 2027 GMT
  host: help.precoro.com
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
- cert_expires: Feb 22 23:39:35 2027 GMT
  host: api.precoro.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Precoro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Precoro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Precoro
provider_slug: precoro
slug: precoro-domain-security
source_filename: precoro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.precoro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:39:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.precoro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:11:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.precoro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:39:35 2027 GMT\n  hsts: null\ndomains:\n- domain: precoro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/precoro/security/precoro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Procurement
- Spend Management
- Vendor Management
- Purchase-To-Pay
- AP Automation
- Contract Management
- AI Procurement
---
