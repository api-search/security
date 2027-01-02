---
api_specs:
- filename: rctracks-io-openapi.json
  format: json
  label: RCTracks API
  slug: rctracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rctracks-io/openapi/rctracks-io-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rctracks.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Feb 20 18:27:40 2027 GMT
  host: rctracks.io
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
name: RCTracks.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RCTracks.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RCTracks.io
provider_slug: rctracks-io
slug: rctracks-io-domain-security
source_filename: rctracks-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rctracks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:27:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rctracks.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rctracks-io/security/rctracks-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- RC
- Tracks
- Clubs
- Races
- Community
- Hobby
---
