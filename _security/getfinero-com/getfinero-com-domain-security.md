---
api_specs:
- filename: getfinero-com-aging-api-openapi.yml
  format: yaml
  label: Finero Aging API
  slug: getfinero-com-aging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-aging-api-openapi.yml
- filename: getfinero-com-api-context-api-openapi.yml
  format: yaml
  label: Finero API context API
  slug: getfinero-com-api-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-api-context-api-openapi.yml
- filename: getfinero-com-erp-sync-api-openapi.yml
  format: yaml
  label: Finero ERP sync API
  slug: getfinero-com-erp-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-erp-sync-api-openapi.yml
- filename: getfinero-com-integrations-api-openapi.yml
  format: yaml
  label: Finero Integrations API
  slug: getfinero-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-integrations-api-openapi.yml
- filename: getfinero-com-invoices-api-openapi.yml
  format: yaml
  label: Finero Invoices API
  slug: getfinero-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-invoices-api-openapi.yml
- filename: getfinero-com-payment-links-api-openapi.yml
  format: yaml
  label: Finero Payment links API
  slug: getfinero-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-payment-links-api-openapi.yml
- filename: getfinero-com-payments-api-openapi.yml
  format: yaml
  label: Finero Payments API
  slug: getfinero-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-payments-api-openapi.yml
- filename: getfinero-com-scheduler-api-openapi.yml
  format: yaml
  label: Finero Scheduler API
  slug: getfinero-com-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-scheduler-api-openapi.yml
- filename: getfinero-com-tasks-api-openapi.yml
  format: yaml
  label: Finero Tasks API
  slug: getfinero-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-tasks-api-openapi.yml
- filename: getfinero-com-workflows-api-openapi.yml
  format: yaml
  label: Finero Workflows API
  slug: getfinero-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfinero-com/openapi/getfinero-com-workflows-api-openapi.yml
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
  domain: getfinero.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 22:14:19 2027 GMT
  host: getfinero.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 22:35:58 2027 GMT
  host: api.getfinero.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Finero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finero, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Finero
provider_slug: getfinero-com
slug: getfinero-com-domain-security
source_filename: getfinero-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getfinero.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 22:14:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getfinero.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:35:58 2027 GMT\n  hsts: null\ndomains:\n- domain: getfinero.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getfinero-com/security/getfinero-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- B2B
- Payments
- Automation
- ERP
---
