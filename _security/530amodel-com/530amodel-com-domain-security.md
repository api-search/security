---
api_specs:
- filename: 530amodel-com-project-api-openapi.yml
  format: yaml
  label: 530A Model Project API
  slug: 530amodel-com-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/530amodel-com/openapi/530amodel-com-project-api-openapi.yml
- filename: 530amodel-com-returns-api-openapi.yml
  format: yaml
  label: 530A Model Returns API
  slug: 530amodel-com-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/530amodel-com/openapi/530amodel-com-returns-api-openapi.yml
- filename: 530amodel-com-rules-api-openapi.yml
  format: yaml
  label: 530A Model Rules API
  slug: 530amodel-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/530amodel-com/openapi/530amodel-com-rules-api-openapi.yml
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
  domain: 530amodel.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 08:54:17 2027 GMT
  host: 530amodel.com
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
- cert_expires: Feb 12 15:31:18 2027 GMT
  host: api.530amodel.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 530A Model Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 530A Model, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: 530A Model
provider_slug: 530amodel-com
slug: 530amodel-com-domain-security
source_filename: 530amodel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 530amodel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 08:54:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.530amodel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:31:18 2027 GMT\n  hsts: null\ndomains:\n- domain: 530amodel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/530amodel-com/security/530amodel-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Education
- Open Source
- Calculator
- Public Good
---
