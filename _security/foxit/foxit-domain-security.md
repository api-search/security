---
api_specs:
- filename: foxit-document-generation-api-openapi.yml
  format: yaml
  label: Foxit eSign Document Generation API
  slug: foxit-document-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxit/openapi/foxit-document-generation-api-openapi.yml
- filename: foxit-documents-api-openapi.yml
  format: yaml
  label: Foxit eSign Documents API
  slug: foxit-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxit/openapi/foxit-documents-api-openapi.yml
- filename: foxit-foxit-esign-api-api-openapi.yml
  format: yaml
  label: Foxit eSign Foxit ESign API
  slug: foxit-foxit-esign-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxit/openapi/foxit-foxit-esign-api-api-openapi.yml
- filename: foxit-pdf-services-api-openapi.yml
  format: yaml
  label: Foxit eSign Pdf Services API
  slug: foxit-pdf-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxit/openapi/foxit-pdf-services-api-openapi.yml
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
  domain: foxit.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Feb  2 12:33:51 2027 GMT
  host: foxit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 12:29:35 2027 GMT
  host: developers.foxit.com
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
- cert_expires: Feb 12 05:07:11 2027 GMT
  host: na1.fusion.foxit.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Foxit eSign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foxit eSign, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Foxit eSign
provider_slug: foxit
slug: foxit-domain-security
source_filename: foxit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foxit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:33:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.foxit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:29:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: na1.fusion.foxit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:07:11 2027 GMT\n  hsts: null\ndomains:\n- domain: foxit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foxit/security/foxit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Document Management
- PDF
- Cloud APIs
- Enterprise Software
- Workflow Automation
---
