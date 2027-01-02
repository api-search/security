---
api_specs:
- filename: dottedsign-com-download-api-openapi.yml
  format: yaml
  label: DottedSign Download API
  slug: dottedsign-com-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottedsign-com/openapi/dottedsign-com-download-api-openapi.yml
- filename: dottedsign-com-general-api-openapi.yml
  format: yaml
  label: DottedSign General API
  slug: dottedsign-com-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottedsign-com/openapi/dottedsign-com-general-api-openapi.yml
- filename: dottedsign-com-management-api-openapi.yml
  format: yaml
  label: DottedSign Management API
  slug: dottedsign-com-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottedsign-com/openapi/dottedsign-com-management-api-openapi.yml
- filename: dottedsign-com-seal-api-openapi.yml
  format: yaml
  label: DottedSign Seal API
  slug: dottedsign-com-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottedsign-com/openapi/dottedsign-com-seal-api-openapi.yml
- filename: dottedsign-com-signature-api-openapi.yml
  format: yaml
  label: DottedSign Signature API
  slug: dottedsign-com-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottedsign-com/openapi/dottedsign-com-signature-api-openapi.yml
- filename: dottedsign-com-signing-api-openapi.yml
  format: yaml
  label: DottedSign Signing API
  slug: dottedsign-com-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottedsign-com/openapi/dottedsign-com-signing-api-openapi.yml
- filename: dottedsign-com-signtask-api-openapi.yml
  format: yaml
  label: DottedSign Sign Task API
  slug: dottedsign-com-signtask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottedsign-com/openapi/dottedsign-com-signtask-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dottedsign.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: May  3 23:59:59 2027 GMT
  host: dottedsign.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 19:58:14 2027 GMT
  host: developer.dottedsign.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May  2 23:59:59 2027 GMT
  host: api.dottedsign.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DottedSign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DottedSign, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DottedSign
provider_slug: dottedsign-com
slug: dottedsign-com-domain-security
source_filename: dottedsign-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dottedsign.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.dottedsign.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 19:58:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dottedsign.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dottedsign.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n\
  \  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dottedsign-com/security/dottedsign-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Signature
- Workflows
- Software-as-a-Service
- Document Management
---
