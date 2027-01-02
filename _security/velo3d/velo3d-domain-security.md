---
api_specs:
- filename: velo3d-openapi.yml
  format: yaml
  label: Velo3D Sapphire Printers
  slug: sapphire-printers
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velo3d/openapi/_original/velo3d-openapi.yml
- filename: velo3d-openapi.yml
  format: yaml
  label: Velo3D Flow Print Preparation
  slug: flow-print-prep
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velo3d/openapi/_original/velo3d-openapi.yml
- filename: velo3d-openapi.yml
  format: yaml
  label: Velo3D Assure Quality Assurance
  slug: assure-qa
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velo3d/openapi/_original/velo3d-openapi.yml
- filename: velo3d-openapi.yml
  format: yaml
  label: Velo3D Intelligent Fusion
  slug: intelligent-fusion
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velo3d/openapi/_original/velo3d-openapi.yml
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
  domain: velo3d.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - dropbox
  - google
  - slack
hosts:
- cert_expires: Mar  1 09:50:43 2027 GMT
  host: velo3d.com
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
name: Velo3D Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Velo3D, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Velo3D
provider_slug: velo3d
slug: velo3d-domain-security
source_filename: velo3d-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: velo3d.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 09:50:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: velo3d.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - dropbox\n  - google\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/velo3d/security/velo3d-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- 3D Printing
- Metal 3D Printing
- Laser Powder Bed Fusion
- Aerospace
- Defense
---
