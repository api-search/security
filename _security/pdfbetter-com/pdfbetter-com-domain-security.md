---
api_specs:
- filename: pdfbetter-com-bulk-fill-api-openapi.yml
  format: yaml
  label: PDFBetter Bulk fill API
  slug: pdfbetter-com-bulk-fill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-bulk-fill-api-openapi.yml
- filename: pdfbetter-com-documents-api-openapi.yml
  format: yaml
  label: PDFBetter Documents API
  slug: pdfbetter-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-documents-api-openapi.yml
- filename: pdfbetter-com-forms-api-openapi.yml
  format: yaml
  label: PDFBetter Forms API
  slug: pdfbetter-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-forms-api-openapi.yml
- filename: pdfbetter-com-signature-requests-api-openapi.yml
  format: yaml
  label: PDFBetter Signature requests API
  slug: pdfbetter-com-signature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-signature-requests-api-openapi.yml
- filename: pdfbetter-com-templates-api-openapi.yml
  format: yaml
  label: PDFBetter Templates API
  slug: pdfbetter-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-templates-api-openapi.yml
- filename: pdfbetter-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: PDFBetter Webhook endpoints API
  slug: pdfbetter-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-webhook-endpoints-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pdfbetter.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 15:58:47 2027 GMT
  host: pdfbetter.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 16 02:03:28 2027 GMT
  host: api.pdfbetter.com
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
name: PDFBetter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDFBetter, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PDFBetter
provider_slug: pdfbetter-com
slug: pdfbetter-com-domain-security
source_filename: pdfbetter-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfbetter.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:58:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pdfbetter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 02:03:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pdfbetter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdfbetter-com/security/pdfbetter-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- PDF
- Editor
- Automation
---
