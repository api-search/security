---
api_specs:
- filename: workmagic-io-enrich-orders-api-openapi.yml
  format: yaml
  label: WorkMagic Enrich Orders API
  slug: workmagic-io-enrich-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-enrich-orders-api-openapi.yml
- filename: workmagic-io-extras-api-openapi.yml
  format: yaml
  label: WorkMagic Extras API
  slug: workmagic-io-extras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-extras-api-openapi.yml
- filename: workmagic-io-orders-api-openapi.yml
  format: yaml
  label: WorkMagic Orders API
  slug: workmagic-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-orders-api-openapi.yml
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
  domain: workmagic.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
hosts:
- cert_expires: Feb 25 04:18:50 2027 GMT
  host: workmagic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 19:05:06 2027 GMT
  host: developer.workmagic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 19:05:06 2027 GMT
  host: store-api.workmagic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: WorkMagic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WorkMagic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WorkMagic
provider_slug: workmagic-io
slug: workmagic-io-domain-security
source_filename: workmagic-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workmagic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:18:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.workmagic.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:05:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: store-api.workmagic.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:05:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: workmagic.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n \
  \ mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workmagic-io/security/workmagic-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Incrementality
- Attribution
- Media Mix Modeling
- Marketing Analytics
---
