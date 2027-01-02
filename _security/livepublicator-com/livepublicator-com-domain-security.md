---
api_specs:
- filename: livepublicator-com-credits-api-openapi.yml
  format: yaml
  label: LivePublicator Credits API
  slug: livepublicator-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepublicator-com/openapi/livepublicator-com-credits-api-openapi.yml
- filename: livepublicator-com-releases-api-openapi.yml
  format: yaml
  label: LivePublicator Releases API
  slug: livepublicator-com-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepublicator-com/openapi/livepublicator-com-releases-api-openapi.yml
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
  domain: livepublicator.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 23 12:42:57 2027 GMT
  host: livepublicator.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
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
name: LivePublicator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LivePublicator, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LivePublicator
provider_slug: livepublicator-com
slug: livepublicator-com-domain-security
source_filename: livepublicator-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: livepublicator.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 12:42:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: livepublicator.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/livepublicator-com/security/livepublicator-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Press Releases
- AI‑ready publishing
- Company newsroom
- Content Publishing
---
