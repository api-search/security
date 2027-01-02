---
api_specs:
- filename: setluca-com-openapi-generated.yml
  format: yaml
  label: SetLuca API
  slug: setluca-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/setluca-com/openapi/_ae-authored/setluca-com-openapi-generated.yml
- filename: setluca-com-openapi-openapi.json
  format: json
  label: SetLuca Openapi API
  slug: setluca-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/setluca-com/openapi/_original/setluca-com-openapi-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - aid
      target: setluca.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: setluca.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Feb 25 08:32:19 2027 GMT
  host: setluca.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 24 18:53:54 2027 GMT
  host: api.setluca.com
  hsts: null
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
name: SetLuca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SetLuca, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SetLuca
provider_slug: setluca-com
slug: setluca-com-domain-security
source_filename: setluca-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: setluca.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:32:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.setluca.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:53:54 2027 GMT\n  hsts: null\ndomains:\n- domain: setluca.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: setluca.com\n\
  \      alpn:\n      - aid\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/setluca-com/security/setluca-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DM sales
- Messaging automation
- Instagram
- Messenger
- Telegram
---
