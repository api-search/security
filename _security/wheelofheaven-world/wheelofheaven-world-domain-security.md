---
api_specs:
- filename: wheelofheaven-world-openapi-generated.yml
  format: yaml
  label: Wheel of Heaven API
  slug: wheelofheaven-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wheelofheaven-world/openapi/_ae-authored/wheelofheaven-world-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.wheelofheaven.world
    published: true
  dnssec: true
  dnssec_validated: true
  domain: wheelofheaven.world
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 13:12:46 2027 GMT
  host: wheelofheaven.world
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb 10 23:55:11 2027 GMT
  host: docs.wheelofheaven.world
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb  7 12:54:33 2027 GMT
  host: api.wheelofheaven.world
  hsts: true
  hsts_max_age: 2592000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wheel of Heaven Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wheel of Heaven, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Wheel of Heaven
provider_slug: wheelofheaven-world
slug: wheelofheaven-world-domain-security
source_filename: wheelofheaven-world-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wheelofheaven.world\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 13:12:46 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.wheelofheaven.world\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:55:11 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.wheelofheaven.world\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:54:33 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: wheelofheaven.world\n  dnssec: true\n  dnssec_validated: true\n\
  \  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.wheelofheaven.world\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/wheelofheaven-world/security/wheelofheaven-world-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Knowledge
- Open Source
- Community
- Mythology
- Astronomy
---
