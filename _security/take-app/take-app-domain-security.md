---
api_specs:
- filename: take-app-categories-api-openapi.yml
  format: yaml
  label: Take App Categories API
  slug: take-app-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-categories-api-openapi.yml
- filename: take-app-customers-api-openapi.yml
  format: yaml
  label: Take App Customers API
  slug: take-app-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-customers-api-openapi.yml
- filename: take-app-inventory-api-openapi.yml
  format: yaml
  label: Take App Inventory API
  slug: take-app-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-inventory-api-openapi.yml
- filename: take-app-me-api-openapi.yml
  format: yaml
  label: Take App Me API
  slug: take-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-me-api-openapi.yml
- filename: take-app-message-templates-api-openapi.yml
  format: yaml
  label: Take App Message templates API
  slug: take-app-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-message-templates-api-openapi.yml
- filename: take-app-messages-api-openapi.yml
  format: yaml
  label: Take App Messages API
  slug: take-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-messages-api-openapi.yml
- filename: take-app-orders-api-openapi.yml
  format: yaml
  label: Take App Orders API
  slug: take-app-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-orders-api-openapi.yml
- filename: take-app-products-api-openapi.yml
  format: yaml
  label: Take App Products API
  slug: take-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: take.app
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 24 22:06:30 2027 GMT
  host: www.take.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Take App Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Take App, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Take App
provider_slug: take-app
slug: take-app-domain-security
source_filename: take-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.take.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:06:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: take.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/take-app/security/take-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Commerce
- WhatsApp
- Online Store
- Order
- Payments
- Point-of-Sale
- MCP
---
