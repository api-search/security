---
api_specs:
- filename: moddable-games-call-api-openapi.yml
  format: yaml
  label: Moddable.Games Call API
  slug: moddable-games-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moddable-games/openapi/moddable-games-call-api-openapi.yml
- filename: moddable-games-tools-api-openapi.yml
  format: yaml
  label: Moddable.Games Tools API
  slug: moddable-games-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moddable-games/openapi/moddable-games-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: moddable.games
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 11:36:35 2027 GMT
  host: moddable.games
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
- cert_expires: Mar  3 17:18:41 2027 GMT
  host: tools.moddable.games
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Moddable.Games Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moddable.Games, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Moddable.Games
provider_slug: moddable-games
slug: moddable-games-domain-security
source_filename: moddable-games-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moddable.games\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:36:35 2027 GMT\n  hsts: false\n- host: tools.moddable.games\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:18:41 2027 GMT\n  hsts: false\ndomains:\n- domain: moddable.games\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moddable-games/security/moddable-games-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Board Game
- Open Source
- Community
- CC0
- Modding
---
