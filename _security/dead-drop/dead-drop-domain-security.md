---
api_specs:
- filename: dead-drop-documentation-api-openapi.yml
  format: yaml
  label: Dead Drop Documentation API
  slug: dead-drop-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dead-drop/openapi/dead-drop-documentation-api-openapi.yml
- filename: dead-drop-drops-api-openapi.yml
  format: yaml
  label: Dead Drop Drops API
  slug: dead-drop-drops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dead-drop/openapi/dead-drop-drops-api-openapi.yml
- filename: dead-drop-health-api-openapi.yml
  format: yaml
  label: Dead Drop Health API
  slug: dead-drop-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dead-drop/openapi/dead-drop-health-api-openapi.yml
- filename: dead-drop-history-api-openapi.yml
  format: yaml
  label: Dead Drop History API
  slug: dead-drop-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dead-drop/openapi/dead-drop-history-api-openapi.yml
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
  domain: dead-drop.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 15:10:54 2027 GMT
  host: dead-drop.xyz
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
- cert_expires: Feb  6 19:44:24 2027 GMT
  host: api.dead-drop.xyz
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
name: Dead Drop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dead Drop, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Dead Drop
provider_slug: dead-drop
slug: dead-drop-domain-security
source_filename: dead-drop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dead-drop.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 15:10:54 2027 GMT\n  hsts: null\n- host: api.dead-drop.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:44:24 2027 GMT\n  hsts: null\ndomains:\n- domain: dead-drop.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dead-drop/security/dead-drop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Messaging
- Privacy
- Anonymous
- Open Source
---
