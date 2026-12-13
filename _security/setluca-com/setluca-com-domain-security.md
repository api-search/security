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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-24'
    index:
    - alpn:
      - aid
      target: setluca.com
    published: true
  dnssec: true
  domain: setluca.com
  spf: true
hosts:
- cert_expires: Feb 17 19:23:21 2027 GMT
  host: setluca.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SetLuca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SetLuca, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SetLuca
provider_slug: setluca-com
slug: setluca-com-domain-security
source_filename: setluca-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: setluca.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:23:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: setluca.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: true\n    index:\n    - target: setluca.com\n      alpn:\n      - aid\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/setluca-com/security/setluca-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DM sales
- Messaging automation
- Instagram
- Messenger
- Telegram
---
