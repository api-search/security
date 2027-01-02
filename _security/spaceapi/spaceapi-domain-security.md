---
api_specs:
- filename: spaceapi-directory-api-openapi.yml
  format: yaml
  label: SpaceAPI Directory API
  slug: spaceapi-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceapi/openapi/spaceapi-directory-api-openapi.yml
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
  domain: spaceapi.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 17:16:25 2027 GMT
  host: spaceapi.io
  hsts: true
  hsts_max_age: 315360000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: collector.spaceapi.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SpaceAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpaceAPI, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SpaceAPI
provider_slug: spaceapi
slug: spaceapi-domain-security
source_filename: spaceapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spaceapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:16:25 2027 GMT\n  hsts: true\n  hsts_max_age: 315360000\n- host: collector.spaceapi.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: spaceapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spaceapi/security/spaceapi-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Co-Working
- Event Spaces
- Maker Spaces
- Hackerspaces
- Community
- Open Standard
---
