---
api_specs:
- filename: emisorasdecolombia-com-datos-api-openapi.yml
  format: yaml
  label: Emisoras de Colombia Datos API
  slug: emisorasdecolombia-com-datos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emisorasdecolombia-com/openapi/emisorasdecolombia-com-datos-api-openapi.yml
- filename: emisorasdecolombia-com-escuchar-api-openapi.yml
  format: yaml
  label: Emisoras de Colombia Escuchar API
  slug: emisorasdecolombia-com-escuchar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emisorasdecolombia-com/openapi/emisorasdecolombia-com-escuchar-api-openapi.yml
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
  domain: emisorasdecolombia.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 04:14:23 2027 GMT
  host: emisorasdecolombia.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Emisoras de Colombia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emisoras de Colombia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Emisoras de Colombia
provider_slug: emisorasdecolombia-com
slug: emisorasdecolombia-com-domain-security
source_filename: emisorasdecolombia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emisorasdecolombia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 04:14:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: emisorasdecolombia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emisorasdecolombia-com/security/emisorasdecolombia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Radio
- Streaming
- Colombia
- Media
- Free
---
