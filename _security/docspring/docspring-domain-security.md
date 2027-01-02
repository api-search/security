---
api_specs:
- filename: docspring-authentication-api-openapi.yml
  format: yaml
  label: DocSpring Authentication API
  slug: docspring-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspring/openapi/docspring-authentication-api-openapi.yml
- filename: docspring-combine-pdfs-api-openapi.yml
  format: yaml
  label: DocSpring Combine PDFs API
  slug: docspring-combine-pdfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspring/openapi/docspring-combine-pdfs-api-openapi.yml
- filename: docspring-custom-files-api-openapi.yml
  format: yaml
  label: DocSpring Custom Files API
  slug: docspring-custom-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspring/openapi/docspring-custom-files-api-openapi.yml
- filename: docspring-data-requests-api-openapi.yml
  format: yaml
  label: DocSpring Data Requests API
  slug: docspring-data-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspring/openapi/docspring-data-requests-api-openapi.yml
- filename: docspring-folders-api-openapi.yml
  format: yaml
  label: DocSpring Folders API
  slug: docspring-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspring/openapi/docspring-folders-api-openapi.yml
- filename: docspring-pdf-submissions-api-openapi.yml
  format: yaml
  label: DocSpring PDF Submissions API
  slug: docspring-pdf-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspring/openapi/docspring-pdf-submissions-api-openapi.yml
- filename: docspring-submission-batches-api-openapi.yml
  format: yaml
  label: DocSpring Submission Batches API
  slug: docspring-submission-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspring/openapi/docspring-submission-batches-api-openapi.yml
- filename: docspring-templates-api-openapi.yml
  format: yaml
  label: DocSpring Templates API
  slug: docspring-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspring/openapi/docspring-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: docspring.com
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - postman
  - stripe
hosts:
- cert_expires: Jan 30 23:52:44 2027 GMT
  host: docspring.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 14:59:45 2027 GMT
  host: sync.api.docspring.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DocSpring Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DocSpring, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DocSpring
provider_slug: docspring
slug: docspring-domain-security
source_filename: docspring-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docspring.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:52:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sync.api.docspring.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:59:45 2027 GMT\n  hsts: null\ndomains:\n- domain: docspring.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n\
  \  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docspring/security/docspring-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- PDF
- Document Generation
- PDF Templates
- E-Signature
- Forms
- HTML to PDF
- Document Automation
---
