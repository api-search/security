---
api_specs:
- filename: movekit-com-account-api-openapi.yml
  format: yaml
  label: MoveKit Account API
  slug: movekit-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-account-api-openapi.yml
- filename: movekit-com-deliveries-api-openapi.yml
  format: yaml
  label: MoveKit Deliveries API
  slug: movekit-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-deliveries-api-openapi.yml
- filename: movekit-com-exercises-api-openapi.yml
  format: yaml
  label: MoveKit Exercises API
  slug: movekit-com-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-exercises-api-openapi.yml
- filename: movekit-com-taxonomies-api-openapi.yml
  format: yaml
  label: MoveKit Taxonomies API
  slug: movekit-com-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-taxonomies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: movekit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 14:30:38 2027 GMT
  host: movekit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 10:12:52 2027 GMT
  host: api.movekit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MoveKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MoveKit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MoveKit
provider_slug: movekit-com
slug: movekit-com-domain-security
source_filename: movekit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: movekit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:30:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.movekit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:12:52 2027 GMT\n  hsts: null\ndomains:\n- domain: movekit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/movekit-com/security/movekit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fitness
- Animation
- 3D
---
