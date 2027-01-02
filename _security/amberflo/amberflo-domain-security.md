---
api_specs:
- filename: amberflo-customers-api-openapi.yml
  format: yaml
  label: Amberflo Customers API
  slug: amberflo-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amberflo/openapi/amberflo-customers-api-openapi.yml
- filename: amberflo-event-ingestion-api-openapi.yml
  format: yaml
  label: Amberflo Event Ingestion API
  slug: amberflo-event-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amberflo/openapi/amberflo-event-ingestion-api-openapi.yml
- filename: amberflo-filtering-rules-api-openapi.yml
  format: yaml
  label: Amberflo Filtering Rules API
  slug: amberflo-filtering-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amberflo/openapi/amberflo-filtering-rules-api-openapi.yml
- filename: amberflo-invoices-api-openapi.yml
  format: yaml
  label: Amberflo Invoices API
  slug: amberflo-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amberflo/openapi/amberflo-invoices-api-openapi.yml
- filename: amberflo-meter-definitions-api-openapi.yml
  format: yaml
  label: Amberflo Meter Definitions API
  slug: amberflo-meter-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amberflo/openapi/amberflo-meter-definitions-api-openapi.yml
- filename: amberflo-prepaid-orders-api-openapi.yml
  format: yaml
  label: Amberflo Prepaid Orders API
  slug: amberflo-prepaid-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amberflo/openapi/amberflo-prepaid-orders-api-openapi.yml
- filename: amberflo-pricing-plans-api-openapi.yml
  format: yaml
  label: Amberflo Pricing Plans API
  slug: amberflo-pricing-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amberflo/openapi/amberflo-pricing-plans-api-openapi.yml
- filename: amberflo-usage-queries-api-openapi.yml
  format: yaml
  label: Amberflo Usage Queries API
  slug: amberflo-usage-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amberflo/openapi/amberflo-usage-queries-api-openapi.yml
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
  domain: amberflo.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: www.amberflo.io
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
- cert_expires: Feb 15 04:17:28 2027 GMT
  host: docs.amberflo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 01:04:10 2027 GMT
  host: app.amberflo.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amberflo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amberflo, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Amberflo
provider_slug: amberflo
slug: amberflo-domain-security
source_filename: amberflo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.amberflo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: false\n- host: docs.amberflo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:17:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.amberflo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 01:04:10 2027 GMT\n  hsts: null\ndomains:\n- domain: amberflo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amberflo/security/amberflo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Usage-Based Billing
- Metering
- FinOps
- AI Cost Management
- Billing
- Monetization
---
