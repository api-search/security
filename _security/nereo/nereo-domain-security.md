---
api_specs:
- filename: nereo-api-reference-openapi-generated.yml
  format: yaml
  label: Nereo Overview API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nereo/openapi/_ae-authored/nereo-api-reference-openapi-generated.yml
- filename: nereo-core-openapi-generated.yml
  format: yaml
  label: Nereo core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nereo/openapi/_ae-authored/nereo-core-openapi-generated.yml
- filename: nereo-models-openapi-generated.yml
  format: yaml
  label: Nereo Overview API
  slug: models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nereo/openapi/_ae-authored/nereo-models-openapi-generated.yml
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
  domain: nereo.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 01:19:00 2027 GMT
  host: www.nereo.io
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
- cert_expires: Jan 21 12:12:46 2027 GMT
  host: api.nereo.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nereo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nereo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nereo
provider_slug: nereo
slug: nereo-domain-security
source_filename: nereo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nereo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 01:19:00 2027 GMT\n  hsts: false\n- host: api.nereo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 12:12:46 2027 GMT\n  hsts: false\ndomains:\n- domain: nereo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nereo/security/nereo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Video Generation
- Marketing
- Creator Tools
- Software-as-a-Service
---
