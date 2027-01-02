---
api_specs:
- filename: parsio-documents-api-openapi.yml
  format: yaml
  label: Parsio Documents API
  slug: parsio-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsio/openapi/parsio-documents-api-openapi.yml
- filename: parsio-mailboxes-api-openapi.yml
  format: yaml
  label: Parsio Mailboxes API
  slug: parsio-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsio/openapi/parsio-mailboxes-api-openapi.yml
- filename: parsio-templates-api-openapi.yml
  format: yaml
  label: Parsio Templates API
  slug: parsio-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsio/openapi/parsio-templates-api-openapi.yml
- filename: parsio-webhooks-api-openapi.yml
  format: yaml
  label: Parsio Webhooks API
  slug: parsio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsio/openapi/parsio-webhooks-api-openapi.yml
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
  domain: parsio.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 07:10:32 2027 GMT
  host: parsio.io
  hsts: false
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
- cert_expires: Feb 21 04:03:45 2027 GMT
  host: help.parsio.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 08:33:57 2027 GMT
  host: api.parsio.io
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
name: Parsio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parsio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Parsio
provider_slug: parsio
slug: parsio-domain-security
source_filename: parsio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parsio.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:10:32 2027 GMT\n  hsts: false\n- host: help.parsio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:03:45 2027 GMT\n  hsts: false\n- host: api.parsio.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:33:57 2027 GMT\n  hsts: null\ndomains:\n- domain: parsio.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parsio/security/parsio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Document Parsing
- Email Parsing
- OCR
- Data Extraction
---
