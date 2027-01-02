---
api_specs:
- filename: timbrix-mx-api-keys-api-openapi.yml
  format: yaml
  label: Timbrix API Keys API
  slug: timbrix-mx-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-api-keys-api-openapi.yml
- filename: timbrix-mx-audit-logs-api-openapi.yml
  format: yaml
  label: Timbrix Audit Logs API
  slug: timbrix-mx-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-audit-logs-api-openapi.yml
- filename: timbrix-mx-auth-api-openapi.yml
  format: yaml
  label: Timbrix Auth API
  slug: timbrix-mx-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-auth-api-openapi.yml
- filename: timbrix-mx-customers-api-openapi.yml
  format: yaml
  label: Timbrix Customers API
  slug: timbrix-mx-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-customers-api-openapi.yml
- filename: timbrix-mx-invoices-api-openapi.yml
  format: yaml
  label: Timbrix Invoices API
  slug: timbrix-mx-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-invoices-api-openapi.yml
- filename: timbrix-mx-monitoring-api-openapi.yml
  format: yaml
  label: Timbrix Monitoring API
  slug: timbrix-mx-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-monitoring-api-openapi.yml
- filename: timbrix-mx-oauth-api-openapi.yml
  format: yaml
  label: Timbrix OAuth API
  slug: timbrix-mx-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-oauth-api-openapi.yml
- filename: timbrix-mx-organizations-api-openapi.yml
  format: yaml
  label: Timbrix Organizations API
  slug: timbrix-mx-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-organizations-api-openapi.yml
- filename: timbrix-mx-partners-admin-api-openapi.yml
  format: yaml
  label: Timbrix Partners Admin API
  slug: timbrix-mx-partners-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-partners-admin-api-openapi.yml
- filename: timbrix-mx-partners-api-openapi.yml
  format: yaml
  label: Timbrix Partners API
  slug: timbrix-mx-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-partners-api-openapi.yml
- filename: timbrix-mx-products-api-openapi.yml
  format: yaml
  label: Timbrix Products API
  slug: timbrix-mx-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-products-api-openapi.yml
- filename: timbrix-mx-request-logs-api-openapi.yml
  format: yaml
  label: Timbrix Request Logs API
  slug: timbrix-mx-request-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-request-logs-api-openapi.yml
- filename: timbrix-mx-sat-api-openapi.yml
  format: yaml
  label: Timbrix Sat API
  slug: timbrix-mx-sat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-sat-api-openapi.yml
- filename: timbrix-mx-series-api-openapi.yml
  format: yaml
  label: Timbrix Series API
  slug: timbrix-mx-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-series-api-openapi.yml
- filename: timbrix-mx-users-api-openapi.yml
  format: yaml
  label: Timbrix Users API
  slug: timbrix-mx-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-users-api-openapi.yml
- filename: timbrix-mx-webhooks-api-openapi.yml
  format: yaml
  label: Timbrix Webhooks API
  slug: timbrix-mx-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-webhooks-api-openapi.yml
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
  domain: timbrix.mx
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:07:37 2027 GMT
  host: timbrix.mx
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 29 16:00:57 2027 GMT
  host: docs.timbrix.mx
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 23 22:43:31 2027 GMT
  host: api.timbrix.mx
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Timbrix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Timbrix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Timbrix
provider_slug: timbrix-mx
slug: timbrix-mx-domain-security
source_filename: timbrix-mx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: timbrix.mx\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:07:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.timbrix.mx\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:00:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.timbrix.mx\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:43:31 2027 GMT\n  hsts: null\ndomains:\n- domain: timbrix.mx\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/timbrix-mx/security/timbrix-mx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Invoicing
- CFDI
- Mexico
---
