---
api_specs:
- filename: wsystem-dev-billing-api-openapi.yml
  format: yaml
  label: wsystem-dev Billing API
  slug: wsystem-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wsystem-dev/openapi/wsystem-dev-billing-api-openapi.yml
- filename: wsystem-dev-company-api-openapi.yml
  format: yaml
  label: wsystem-dev Company API
  slug: wsystem-dev-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wsystem-dev/openapi/wsystem-dev-company-api-openapi.yml
- filename: wsystem-dev-e-invoice-api-openapi.yml
  format: yaml
  label: wsystem-dev E Invoice API
  slug: wsystem-dev-e-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wsystem-dev/openapi/wsystem-dev-e-invoice-api-openapi.yml
- filename: wsystem-dev-eori-api-openapi.yml
  format: yaml
  label: wsystem-dev EORI API
  slug: wsystem-dev-eori-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wsystem-dev/openapi/wsystem-dev-eori-api-openapi.yml
- filename: wsystem-dev-health-api-openapi.yml
  format: yaml
  label: wsystem-dev Health API
  slug: wsystem-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wsystem-dev/openapi/wsystem-dev-health-api-openapi.yml
- filename: wsystem-dev-kyb-api-openapi.yml
  format: yaml
  label: wsystem-dev KYB API
  slug: wsystem-dev-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wsystem-dev/openapi/wsystem-dev-kyb-api-openapi.yml
- filename: wsystem-dev-sanctions-api-openapi.yml
  format: yaml
  label: wsystem-dev Sanctions API
  slug: wsystem-dev-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wsystem-dev/openapi/wsystem-dev-sanctions-api-openapi.yml
- filename: wsystem-dev-vat-api-openapi.yml
  format: yaml
  label: wsystem-dev VAT API
  slug: wsystem-dev-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wsystem-dev/openapi/wsystem-dev-vat-api-openapi.yml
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
  domain: wsystem.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 08:20:23 2027 GMT
  host: wsystem.dev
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
- cert_expires: Feb 13 04:39:36 2027 GMT
  host: api.wsystem.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: wsystem-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for wsystem-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: wsystem-dev
provider_slug: wsystem-dev
slug: wsystem-dev-domain-security
source_filename: wsystem-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wsystem.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:20:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wsystem.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:39:36 2027 GMT\n  hsts: null\ndomains:\n- domain: wsystem.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wsystem-dev/security/wsystem-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Invoicing
- European
- Compliance
---
