---
api_specs:
- filename: soundza-com-generations-api-openapi.yml
  format: yaml
  label: Soundza Generations API
  slug: soundza-com-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-generations-api-openapi.yml
- filename: soundza-com-music-api-openapi.yml
  format: yaml
  label: Soundza Music API
  slug: soundza-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-music-api-openapi.yml
- filename: soundza-com-packs-api-openapi.yml
  format: yaml
  label: Soundza Packs API
  slug: soundza-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-packs-api-openapi.yml
- filename: soundza-com-removals-api-openapi.yml
  format: yaml
  label: Soundza Removals API
  slug: soundza-com-removals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-removals-api-openapi.yml
- filename: soundza-com-sounds-api-openapi.yml
  format: yaml
  label: Soundza Sounds API
  slug: soundza-com-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-sounds-api-openapi.yml
- filename: soundza-com-uploads-api-openapi.yml
  format: yaml
  label: Soundza Uploads API
  slug: soundza-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-uploads-api-openapi.yml
- filename: soundza-com-variations-api-openapi.yml
  format: yaml
  label: Soundza Variations API
  slug: soundza-com-variations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-variations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: soundza.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 19:13:18 2027 GMT
  host: soundza.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 08:15:44 2027 GMT
  host: api.soundza.com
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
name: Soundza Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Soundza, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Soundza
provider_slug: soundza-com
slug: soundza-com-domain-security
source_filename: soundza-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soundza.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:13:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.soundza.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:15:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: soundza.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soundza-com/security/soundza-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Audio
- Free
- Royalty-Free
- Sound Effects
- Music Loops
- Sample Packs
---
