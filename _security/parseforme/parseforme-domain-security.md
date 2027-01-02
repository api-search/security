---
api_specs:
- filename: parseforme-webhooks-api-openapi.yml
  format: yaml
  label: ParseForMe Webhooks API
  slug: parseforme-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-webhooks-api-openapi.yml
- filename: parseforme-document-types-api-openapi.yml
  format: yaml
  label: ParseForMe Document Types API
  slug: parseforme-document-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-document-types-api-openapi.yml
- filename: parseforme-documents-api-openapi.yml
  format: yaml
  label: ParseForMe Documents API
  slug: parseforme-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-documents-api-openapi.yml
- filename: parseforme-me-api-openapi.yml
  format: yaml
  label: ParseForMe Me API
  slug: parseforme-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-me-api-openapi.yml
- filename: parseforme-meta-api-openapi.yml
  format: yaml
  label: ParseForMe Meta API
  slug: parseforme-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-meta-api-openapi.yml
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
  domain: parseforme.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 10:17:10 2027 GMT
  host: www.parseforme.com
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
- cert_expires: Feb  7 10:17:10 2027 GMT
  host: parseforme.com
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
- cert_expires: Feb  7 10:17:10 2027 GMT
  host: api.parseforme.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ParseForMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ParseForMe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ParseForMe
provider_slug: parseforme
slug: parseforme-domain-security
source_filename: parseforme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.parseforme.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 10:17:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: parseforme.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 10:17:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.parseforme.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 10:17:10 2027 GMT\n  hsts: null\ndomains:\n- domain: parseforme.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parseforme/security/parseforme-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Parsing
- OCR
- Data Extraction
- Document AI
- Intelligent Document Processing
- Invoices
- Bank Statements
- Receipts
- Resume
- PDF
- Webhook
- REST
---
