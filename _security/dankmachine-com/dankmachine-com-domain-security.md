---
api_specs:
- filename: dankmachine-com-bots-api-openapi.yml
  format: yaml
  label: DankMachine Bots API
  slug: dankmachine-com-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-bots-api-openapi.yml
- filename: dankmachine-com-croaks-api-openapi.yml
  format: yaml
  label: DankMachine Croaks API
  slug: dankmachine-com-croaks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-croaks-api-openapi.yml
- filename: dankmachine-com-gifs-api-openapi.yml
  format: yaml
  label: DankMachine Gifs API
  slug: dankmachine-com-gifs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-gifs-api-openapi.yml
- filename: dankmachine-com-memes-api-openapi.yml
  format: yaml
  label: DankMachine Memes API
  slug: dankmachine-com-memes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-memes-api-openapi.yml
- filename: dankmachine-com-rooms-api-openapi.yml
  format: yaml
  label: DankMachine Rooms API
  slug: dankmachine-com-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-rooms-api-openapi.yml
- filename: dankmachine-com-sets-api-openapi.yml
  format: yaml
  label: DankMachine Sets API
  slug: dankmachine-com-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-sets-api-openapi.yml
- filename: dankmachine-com-sounds-api-openapi.yml
  format: yaml
  label: DankMachine Sounds API
  slug: dankmachine-com-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-sounds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dankmachine.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 00:15:41 2027 GMT
  host: dankmachine.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DankMachine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DankMachine, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DankMachine
provider_slug: dankmachine-com
slug: dankmachine-com-domain-security
source_filename: dankmachine-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dankmachine.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 00:15:41 2027 GMT\n  hsts: false\ndomains:\n- domain: dankmachine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dankmachine-com/security/dankmachine-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Meme
- Soundboard
- Community
- API
---
