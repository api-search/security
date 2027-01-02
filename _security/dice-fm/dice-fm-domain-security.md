---
api_specs:
- filename: dice-fm-openapi-generated.yml
  format: yaml
  label: DICE API
  slug: dice-fm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dice-fm/openapi/_ae-authored/dice-fm-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dice.fm
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - notion
  - stripe
hosts:
- cert_expires: Feb 17 17:22:44 2027 GMT
  host: dice.fm
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 17:22:44 2027 GMT
  host: mio.dice.fm
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 17:22:44 2027 GMT
  host: partners-endpoint.dice.fm
  hsts: null
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DICE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DICE, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: DICE
provider_slug: dice-fm
slug: dice-fm-domain-security
source_filename: dice-fm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dice.fm\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 17:22:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mio.dice.fm\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 17:22:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: partners-endpoint.dice.fm\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 17:22:44 2027 GMT\n  hsts: null\ndomains:\n- domain: dice.fm\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - notion\n\
  \  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dice-fm/security/dice-fm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Ticketing
- Live Music
- Event
- GraphQL
- Entertainment
- Partner API
---
