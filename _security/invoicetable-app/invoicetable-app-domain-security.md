---
api_specs:
- filename: invoicetable-app-checkout-api-openapi.yml
  format: yaml
  label: Invoice Table Checkout API
  slug: invoicetable-app-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-checkout-api-openapi.yml
- filename: invoicetable-app-checkout-links-api-openapi.yml
  format: yaml
  label: Invoice Table Checkout Links API
  slug: invoicetable-app-checkout-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-checkout-links-api-openapi.yml
- filename: invoicetable-app-entitlement-api-openapi.yml
  format: yaml
  label: Invoice Table Entitlement API
  slug: invoicetable-app-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-entitlement-api-openapi.yml
- filename: invoicetable-app-mcp-api-openapi.yml
  format: yaml
  label: Invoice Table MCP API
  slug: invoicetable-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-mcp-api-openapi.yml
- filename: invoicetable-app-support-api-openapi.yml
  format: yaml
  label: Invoice Table Support API
  slug: invoicetable-app-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-support-api-openapi.yml
- filename: invoicetable-app-usage-api-openapi.yml
  format: yaml
  label: Invoice Table Usage API
  slug: invoicetable-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: invoicetable.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 19:15:52 2027 GMT
  host: invoicetable.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Invoice Table Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Invoice Table, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Invoice Table
provider_slug: invoicetable-app
slug: invoicetable-app-domain-security
source_filename: invoicetable-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: invoicetable.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:15:52 2027 GMT\n  hsts: false\ndomains:\n- domain: invoicetable.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invoicetable-app/security/invoicetable-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Finance
- Bookkeeping
- Invoices
- Data Extraction
- Software-as-a-Service
- Company
---
