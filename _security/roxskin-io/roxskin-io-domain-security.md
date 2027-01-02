---
api_specs:
- filename: roxskin-io-athletes-api-openapi.yml
  format: yaml
  label: RoxSkin Athletes API
  slug: roxskin-io-athletes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roxskin-io/openapi/roxskin-io-athletes-api-openapi.yml
- filename: roxskin-io-platform-api-openapi.yml
  format: yaml
  label: RoxSkin Platform API
  slug: roxskin-io-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roxskin-io/openapi/roxskin-io-platform-api-openapi.yml
- filename: roxskin-io-races-api-openapi.yml
  format: yaml
  label: RoxSkin Races API
  slug: roxskin-io-races-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roxskin-io/openapi/roxskin-io-races-api-openapi.yml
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
  domain: roxskin.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 06:37:32 2027 GMT
  host: roxskin.io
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
name: RoxSkin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoxSkin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RoxSkin
provider_slug: roxskin-io
slug: roxskin-io-domain-security
source_filename: roxskin-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roxskin.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 06:37:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: roxskin.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roxskin-io/security/roxskin-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Sponsorship
- HYROX
- 3D Avatar
- Community
---
