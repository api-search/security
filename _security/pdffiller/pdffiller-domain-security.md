---
api_specs:
- filename: pdffiller-applications-api-openapi.yml
  format: yaml
  label: PDFfiller Applications API
  slug: pdffiller-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-applications-api-openapi.yml
- filename: pdffiller-auth-api-openapi.yml
  format: yaml
  label: PDFfiller Auth API
  slug: pdffiller-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-auth-api-openapi.yml
- filename: pdffiller-callbacks-api-openapi.yml
  format: yaml
  label: PDFfiller Callbacks API
  slug: pdffiller-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-callbacks-api-openapi.yml
- filename: pdffiller-custom-logos-api-openapi.yml
  format: yaml
  label: PDFfiller Custom Logos API
  slug: pdffiller-custom-logos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-custom-logos-api-openapi.yml
- filename: pdffiller-fillable-forms-api-openapi.yml
  format: yaml
  label: PDFfiller Fillable Forms API
  slug: pdffiller-fillable-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-fillable-forms-api-openapi.yml
- filename: pdffiller-folders-api-openapi.yml
  format: yaml
  label: PDFfiller Folders API
  slug: pdffiller-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-folders-api-openapi.yml
- filename: pdffiller-signature-requests-api-openapi.yml
  format: yaml
  label: PDFfiller Signature Requests API
  slug: pdffiller-signature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-signature-requests-api-openapi.yml
- filename: pdffiller-templates-api-openapi.yml
  format: yaml
  label: PDFfiller Templates API
  slug: pdffiller-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-templates-api-openapi.yml
- filename: pdffiller-tokens-api-openapi.yml
  format: yaml
  label: PDFfiller Tokens API
  slug: pdffiller-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-tokens-api-openapi.yml
- filename: pdffiller-tools-api-openapi.yml
  format: yaml
  label: PDFfiller Tools API
  slug: pdffiller-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-tools-api-openapi.yml
- filename: pdffiller-users-api-openapi.yml
  format: yaml
  label: PDFfiller Users API
  slug: pdffiller-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdffiller/openapi/pdffiller-users-api-openapi.yml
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
  domain: pdffiller.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: www.pdffiller.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 07:20:02 2027 GMT
  host: docs.pdffiller.com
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
- cert_expires: May 25 07:22:50 2027 GMT
  host: api.pdffiller.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PDFfiller Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDFfiller, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PDFfiller
provider_slug: pdffiller
slug: pdffiller-domain-security
source_filename: pdffiller-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pdffiller.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.pdffiller.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 07:20:02 2027 GMT\n  hsts: null\n- host: api.pdffiller.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 07:22:50 2027 GMT\n  hsts: null\ndomains:\n- domain: pdffiller.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdffiller/security/pdffiller-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- E-Signature
- Document Management
- Form Builder
- PDF Editing
- Document Workflow
---
