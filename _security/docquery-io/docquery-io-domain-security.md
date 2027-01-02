---
api_specs:
- filename: docquery-io-example-customers-api-openapi.yml
  format: yaml
  label: DocQuery Example Customers API
  slug: docquery-io-example-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-example-customers-api-openapi.yml
- filename: docquery-io-example-invoices-api-openapi.yml
  format: yaml
  label: DocQuery Example Invoices API
  slug: docquery-io-example-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-example-invoices-api-openapi.yml
- filename: docquery-io-schema-api-openapi.yml
  format: yaml
  label: DocQuery Schema API
  slug: docquery-io-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-schema-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docquery.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 23:09:08 2027 GMT
  host: docquery.io
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DocQuery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DocQuery, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DocQuery
provider_slug: docquery-io
slug: docquery-io-domain-security
source_filename: docquery-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docquery.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:09:08 2027 GMT\n  hsts: false\ndomains:\n- domain: docquery.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docquery-io/security/docquery-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Document Extraction
- Spreadsheets
- PDF
- REST
- GraphQL
- MCP
- Airtable
- Excel
- AI Agents
---
