---
api_specs:
- filename: putput-io-auth-api-openapi.yml
  format: yaml
  label: PutPut Auth API
  slug: putput-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/putput-io/openapi/putput-io-auth-api-openapi.yml
- filename: putput-io-files-api-openapi.yml
  format: yaml
  label: PutPut Files API
  slug: putput-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/putput-io/openapi/putput-io-files-api-openapi.yml
- filename: putput-io-upload-api-openapi.yml
  format: yaml
  label: PutPut Upload API
  slug: putput-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/putput-io/openapi/putput-io-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: putput.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 13:49:56 2027 GMT
  host: putput.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PutPut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PutPut, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PutPut
provider_slug: putput-io
slug: putput-io-domain-security
source_filename: putput-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: putput.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:49:56 2027 GMT\n  hsts: false\ndomains:\n- domain: putput.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/putput-io/security/putput-io-domain-security.yml
summary_line: TLSv1.3
tags:
- File Upload
- API Service
- Cloud Storage
- Software-as-a-Service
- Shutdown
---
