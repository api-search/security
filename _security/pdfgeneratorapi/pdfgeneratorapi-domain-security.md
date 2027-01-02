---
api_specs:
- filename: pdfgeneratorapi-documents-api-openapi.yml
  format: yaml
  label: PDF Generator API Documents API
  slug: pdfgeneratorapi-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfgeneratorapi/openapi/pdfgeneratorapi-documents-api-openapi.yml
- filename: pdfgeneratorapi-templates-api-openapi.yml
  format: yaml
  label: PDF Generator API Templates API
  slug: pdfgeneratorapi-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfgeneratorapi/openapi/pdfgeneratorapi-templates-api-openapi.yml
- filename: pdfgeneratorapi-workspaces-api-openapi.yml
  format: yaml
  label: PDF Generator API Workspaces API
  slug: pdfgeneratorapi-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfgeneratorapi/openapi/pdfgeneratorapi-workspaces-api-openapi.yml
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
  domain: pdfgeneratorapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Feb  8 13:25:54 2027 GMT
  host: pdfgeneratorapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 11 23:59:59 2027 GMT
  host: docs.pdfgeneratorapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: us1.pdfgeneratorapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PDF Generator API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDF Generator API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PDF Generator API
provider_slug: pdfgeneratorapi
slug: pdfgeneratorapi-domain-security
source_filename: pdfgeneratorapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfgeneratorapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:25:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pdfgeneratorapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: us1.pdfgeneratorapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: pdfgeneratorapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdfgeneratorapi/security/pdfgeneratorapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- Document Generation
- Templates
- Reporting
- Workspace
---
