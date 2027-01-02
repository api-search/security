---
api_specs:
- filename: lifestep-io-inspection-api-openapi.yml
  format: yaml
  label: LifeStep Inspection API
  slug: lifestep-io-inspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifestep-io/openapi/lifestep-io-inspection-api-openapi.yml
- filename: lifestep-io-operations-api-openapi.yml
  format: yaml
  label: LifeStep Operations API
  slug: lifestep-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifestep-io/openapi/lifestep-io-operations-api-openapi.yml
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
  domain: lifestep.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 04:04:03 2027 GMT
  host: lifestep.io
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
- cert_expires: Jan 24 12:15:08 2027 GMT
  host: api.lifestep.io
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
name: LifeStep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LifeStep, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LifeStep
provider_slug: lifestep-io
slug: lifestep-io-domain-security
source_filename: lifestep-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lifestep.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 04:04:03 2027 GMT\n  hsts: false\n- host: api.lifestep.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:15:08 2027 GMT\n  hsts: null\ndomains:\n- domain: lifestep.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lifestep-io/security/lifestep-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Education
- Korean
- E-Learning
- Video Courses
- Beginner Friendly
---
