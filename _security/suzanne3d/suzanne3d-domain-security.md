---
api_specs:
- filename: suzanne3d-generations-api-openapi.yml
  format: yaml
  label: Suzanne Generations API
  slug: suzanne3d-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suzanne3d/openapi/suzanne3d-generations-api-openapi.yml
- filename: suzanne3d-jobs-api-openapi.yml
  format: yaml
  label: Suzanne Jobs API
  slug: suzanne3d-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suzanne3d/openapi/suzanne3d-jobs-api-openapi.yml
- filename: suzanne3d-models-api-openapi.yml
  format: yaml
  label: Suzanne Models API
  slug: suzanne3d-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suzanne3d/openapi/suzanne3d-models-api-openapi.yml
- filename: suzanne3d-uploads-api-openapi.yml
  format: yaml
  label: Suzanne Uploads API
  slug: suzanne3d-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suzanne3d/openapi/suzanne3d-uploads-api-openapi.yml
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
  domain: suzanne3d.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 06:48:28 2027 GMT
  host: suzanne3d.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 00:09:27 2027 GMT
  host: console.suzanne3d.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.suzanne3d.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Suzanne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suzanne, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Suzanne
provider_slug: suzanne3d
slug: suzanne3d-domain-security
source_filename: suzanne3d-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suzanne3d.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:48:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: console.suzanne3d.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 00:09:27 2027 GMT\n  hsts: false\n- host: api.suzanne3d.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: suzanne3d.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suzanne3d/security/suzanne3d-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- 3D
- 3D Models
- Generative AI
- Industrial Design
- CAD
- Mesh Generation
- Text-to-3D
- Photo-to-3D
- Manufacturing
---
