---
api_specs:
- filename: helipod-io-container-openapi-generated.yml
  format: yaml
  label: Helipod Container API
  slug: container-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helipod-io/openapi/_ae-authored/helipod-io-container-openapi-generated.yml
- filename: helipod-io-core-openapi-generated.yml
  format: yaml
  label: Helipod core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helipod-io/openapi/_ae-authored/helipod-io-core-openapi-generated.yml
- filename: helipod-io-email-openapi-generated.yml
  format: yaml
  label: Helipod Email API
  slug: email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helipod-io/openapi/_ae-authored/helipod-io-email-openapi-generated.yml
- filename: helipod-io-vps-openapi-generated.yml
  format: yaml
  label: Helipod VPS API
  slug: vps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helipod-io/openapi/_ae-authored/helipod-io-vps-openapi-generated.yml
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
  domain: helipod.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 13 09:18:00 2027 GMT
  host: helipod.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 06:01:31 2027 GMT
  host: docs.helipod.io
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
- cert_expires: Feb 13 09:18:00 2027 GMT
  host: api.helipod.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Helipod Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Helipod, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Helipod
provider_slug: helipod-io
slug: helipod-io-domain-security
source_filename: helipod-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: helipod.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:18:00 2027 GMT\n  hsts: null\n- host: docs.helipod.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:01:31 2027 GMT\n  hsts: false\n- host: api.helipod.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:18:00 2027 GMT\n  hsts: null\ndomains:\n- domain: helipod.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helipod-io/security/helipod-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud
- Platform-as-a-Service
- Indonesia
- Hosting
- Developers
---
