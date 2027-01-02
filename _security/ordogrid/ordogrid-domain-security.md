---
api_specs:
- filename: ordogrid-clients-api-openapi.yml
  format: yaml
  label: OrdoGrid Clients API
  slug: ordogrid-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-clients-api-openapi.yml
- filename: ordogrid-credit-notes-api-openapi.yml
  format: yaml
  label: OrdoGrid Credit Notes API
  slug: ordogrid-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-credit-notes-api-openapi.yml
- filename: ordogrid-fidelity-api-openapi.yml
  format: yaml
  label: OrdoGrid Fidelity API
  slug: ordogrid-fidelity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-fidelity-api-openapi.yml
- filename: ordogrid-invoices-api-openapi.yml
  format: yaml
  label: OrdoGrid Invoices API
  slug: ordogrid-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-invoices-api-openapi.yml
- filename: ordogrid-meta-api-openapi.yml
  format: yaml
  label: OrdoGrid Meta API
  slug: ordogrid-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-meta-api-openapi.yml
- filename: ordogrid-payments-api-openapi.yml
  format: yaml
  label: OrdoGrid Payments API
  slug: ordogrid-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-payments-api-openapi.yml
- filename: ordogrid-peppol-api-openapi.yml
  format: yaml
  label: OrdoGrid Peppol API
  slug: ordogrid-peppol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-peppol-api-openapi.yml
- filename: ordogrid-quotes-api-openapi.yml
  format: yaml
  label: OrdoGrid Quotes API
  slug: ordogrid-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-quotes-api-openapi.yml
- filename: ordogrid-receipts-api-openapi.yml
  format: yaml
  label: OrdoGrid Receipts API
  slug: ordogrid-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-receipts-api-openapi.yml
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
  domain: ordogrid.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 20:12:56 2027 GMT
  host: ordogrid.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OrdoGrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OrdoGrid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: OrdoGrid
provider_slug: ordogrid
slug: ordogrid-domain-security
source_filename: ordogrid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ordogrid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 20:12:56 2027 GMT\n  hsts: false\ndomains:\n- domain: ordogrid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ordogrid/security/ordogrid-domain-security.yml
summary_line: TLSv1.3
tags:
- Invoicing
- Peppol
- Belgium
- Software-as-a-Service
- Business Documents
---
