---
api_specs:
- filename: docparser-documents-api-openapi.yml
  format: yaml
  label: Docparser Documents API
  slug: docparser-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docparser/openapi/docparser-documents-api-openapi.yml
- filename: docparser-parsers-api-openapi.yml
  format: yaml
  label: Docparser Parsers API
  slug: docparser-parsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docparser/openapi/docparser-parsers-api-openapi.yml
- filename: docparser-ping-api-openapi.yml
  format: yaml
  label: Docparser Ping API
  slug: docparser-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docparser/openapi/docparser-ping-api-openapi.yml
- filename: docparser-results-api-openapi.yml
  format: yaml
  label: Docparser Results API
  slug: docparser-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docparser/openapi/docparser-results-api-openapi.yml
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
  domain: docparser.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  9 11:32:44 2027 GMT
  host: docparser.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: api.docparser.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Docparser Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Docparser, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Docparser
provider_slug: docparser
slug: docparser-domain-security
source_filename: docparser-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docparser.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:32:44 2027 GMT\n  hsts: false\n- host: api.docparser.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: docparser.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docparser/security/docparser-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Parsing
- Data Extraction
- PDF
- OCR
- Document Automation
- Invoices
- Contracts
- REST API
---
