---
api_specs:
- filename: framethrower-discovery-api-openapi.yml
  format: yaml
  label: FrameThrower Discovery API
  slug: framethrower-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/framethrower/openapi/framethrower-discovery-api-openapi.yml
- filename: framethrower-films-api-openapi.yml
  format: yaml
  label: FrameThrower Films API
  slug: framethrower-films-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/framethrower/openapi/framethrower-films-api-openapi.yml
- filename: framethrower-frames-api-openapi.yml
  format: yaml
  label: FrameThrower Frames API
  slug: framethrower-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/framethrower/openapi/framethrower-frames-api-openapi.yml
- filename: framethrower-search-api-openapi.yml
  format: yaml
  label: FrameThrower Search API
  slug: framethrower-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/framethrower/openapi/framethrower-search-api-openapi.yml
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
  domain: framethrower.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 17:49:35 2027 GMT
  host: framethrower.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FrameThrower Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FrameThrower, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FrameThrower
provider_slug: framethrower
slug: framethrower-domain-security
source_filename: framethrower-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: framethrower.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:49:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: framethrower.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/framethrower/security/framethrower-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Film
- Cinematography
- Visual Reference
- Image Search
- Media
- Creative Tools
- MCP
- Agent-Native
---
