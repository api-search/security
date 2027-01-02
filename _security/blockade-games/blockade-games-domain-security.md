---
api_specs:
- filename: blockade-games-skybox-exports-api-openapi.yml
  format: yaml
  label: Blockade Games Skybox Exports API
  slug: blockade-games-skybox-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockade-games/openapi/blockade-games-skybox-exports-api-openapi.yml
- filename: blockade-games-skyboxes-api-openapi.yml
  format: yaml
  label: Blockade Games Skyboxes API
  slug: blockade-games-skyboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockade-games/openapi/blockade-games-skyboxes-api-openapi.yml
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
  domain: blockadelabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Jan 28 14:33:03 2027 GMT
  host: www.blockadelabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 21 12:51:02 2027 GMT
  host: api-documentation.blockadelabs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 12:01:46 2027 GMT
  host: backend.blockadelabs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blockade Games Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blockade Games, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Blockade Games
provider_slug: blockade-games
slug: blockade-games-domain-security
source_filename: blockade-games-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blockadelabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:33:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-documentation.blockadelabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 12:51:02 2027 GMT\n  hsts: false\n- host: backend.blockadelabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 12:01:46 2027 GMT\n  hsts: null\ndomains:\n- domain: blockadelabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blockade-games/security/blockade-games-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Image Generation
- 3D
- Gaming
- Virtual Reality
- Content Generation
- Skybox
---
