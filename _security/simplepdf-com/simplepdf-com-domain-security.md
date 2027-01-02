---
api_specs:
- filename: simplepdf-com-document-api-openapi.yml
  format: yaml
  label: SimplePDF Document API
  slug: simplepdf-com-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplepdf-com/openapi/simplepdf-com-document-api-openapi.yml
- filename: simplepdf-com-submission-api-openapi.yml
  format: yaml
  label: SimplePDF Submission API
  slug: simplepdf-com-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplepdf-com/openapi/simplepdf-com-submission-api-openapi.yml
- filename: simplepdf-com-pre-fill-api-openapi.yml
  format: yaml
  label: SimplePDF Pre Fill API
  slug: simplepdf-com-pre-fill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplepdf-com/openapi/simplepdf-com-pre-fill-api-openapi.yml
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
  domain: simplepdf.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 03:09:39 2027 GMT
  host: simplepdf.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your_company_identifier.simplepdf.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''your_compan'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SimplePDF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SimplePDF, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SimplePDF
provider_slug: simplepdf-com
slug: simplepdf-com-domain-security
source_filename: simplepdf-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simplepdf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:09:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: your_company_identifier.simplepdf.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''your_compan'\n  hsts: null\ndomains:\n- domain: simplepdf.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplepdf-com/security/simplepdf-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- PDF
- Document Editing
- E-Signature
- Forms
- Embedded SDK
- Webhook
- MCP
---
