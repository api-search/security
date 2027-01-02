---
api_specs:
- filename: pieces-applications-api-openapi.yml
  format: yaml
  label: Pieces Applications API
  slug: pieces-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pieces/openapi/pieces-applications-api-openapi.yml
- filename: pieces-assets-api-openapi.yml
  format: yaml
  label: Pieces Assets API
  slug: pieces-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pieces/openapi/pieces-assets-api-openapi.yml
- filename: pieces-conversations-api-openapi.yml
  format: yaml
  label: Pieces Conversations API
  slug: pieces-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pieces/openapi/pieces-conversations-api-openapi.yml
- filename: pieces-formats-api-openapi.yml
  format: yaml
  label: Pieces Formats API
  slug: pieces-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pieces/openapi/pieces-formats-api-openapi.yml
- filename: pieces-models-api-openapi.yml
  format: yaml
  label: Pieces Models API
  slug: pieces-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pieces/openapi/pieces-models-api-openapi.yml
- filename: pieces-qgpt-api-openapi.yml
  format: yaml
  label: Pieces QGPT API
  slug: pieces-qgpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pieces/openapi/pieces-qgpt-api-openapi.yml
- filename: pieces-user-api-openapi.yml
  format: yaml
  label: Pieces User API
  slug: pieces-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pieces/openapi/pieces-user-api-openapi.yml
- filename: pieces-well-known-api-openapi.yml
  format: yaml
  label: Pieces Well Known API
  slug: pieces-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pieces/openapi/pieces-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pieces.app
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 08:33:58 2027 GMT
  host: pieces.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 03:32:08 2027 GMT
  host: docs.pieces.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pieces Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pieces, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pieces
provider_slug: pieces
slug: pieces-domain-security
source_filename: pieces-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pieces.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:33:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pieces.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:32:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pieces.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pieces/security/pieces-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Developer Tools
- On-Device
- Local API
- Long-Term Memory
- Real-Time
---
