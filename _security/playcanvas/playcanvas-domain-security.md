---
api_specs:
- filename: playcanvas-apps-api-openapi.yml
  format: yaml
  label: PlayCanvas Apps API
  slug: playcanvas-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcanvas/openapi/playcanvas-apps-api-openapi.yml
- filename: playcanvas-assets-api-openapi.yml
  format: yaml
  label: PlayCanvas Assets API
  slug: playcanvas-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcanvas/openapi/playcanvas-assets-api-openapi.yml
- filename: playcanvas-branches-api-openapi.yml
  format: yaml
  label: PlayCanvas Branches API
  slug: playcanvas-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcanvas/openapi/playcanvas-branches-api-openapi.yml
- filename: playcanvas-checkpoints-api-openapi.yml
  format: yaml
  label: PlayCanvas Checkpoints API
  slug: playcanvas-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcanvas/openapi/playcanvas-checkpoints-api-openapi.yml
- filename: playcanvas-jobs-api-openapi.yml
  format: yaml
  label: PlayCanvas Jobs API
  slug: playcanvas-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcanvas/openapi/playcanvas-jobs-api-openapi.yml
- filename: playcanvas-projects-api-openapi.yml
  format: yaml
  label: PlayCanvas Projects API
  slug: playcanvas-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcanvas/openapi/playcanvas-projects-api-openapi.yml
- filename: playcanvas-scenes-api-openapi.yml
  format: yaml
  label: PlayCanvas Scenes API
  slug: playcanvas-scenes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcanvas/openapi/playcanvas-scenes-api-openapi.yml
- filename: playcanvas-splats-api-openapi.yml
  format: yaml
  label: PlayCanvas Splats API
  slug: playcanvas-splats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcanvas/openapi/playcanvas-splats-api-openapi.yml
- filename: playcanvas-rate-limits-api-openapi.yml
  format: yaml
  label: PlayCanvas Rate Limits API
  slug: playcanvas-rate-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playcanvas/openapi/playcanvas-rate-limits-api-openapi.yml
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
  domain: playcanvas.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: playcanvas.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 06:46:17 2027 GMT
  host: developer.playcanvas.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PlayCanvas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlayCanvas, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PlayCanvas
provider_slug: playcanvas
slug: playcanvas-domain-security
source_filename: playcanvas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playcanvas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: false\n- host: developer.playcanvas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:46:17 2027 GMT\n  hsts: false\ndomains:\n- domain: playcanvas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playcanvas/security/playcanvas-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- 3D
- Game Engine
- WebGL
- WebGPU
- Graphics
- Developer Tools
- Gaussian Splatting
- Rendering
---
