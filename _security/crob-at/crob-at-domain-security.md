---
api_specs:
- filename: crob-at-account-api-openapi.yml
  format: yaml
  label: crob.at Account API
  slug: crob-at-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-account-api-openapi.yml
- filename: crob-at-feedback-api-openapi.yml
  format: yaml
  label: crob.at Feedback API
  slug: crob-at-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-feedback-api-openapi.yml
- filename: crob-at-generation-api-openapi.yml
  format: yaml
  label: crob.at Generation API
  slug: crob-at-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-generation-api-openapi.yml
- filename: crob-at-reference-api-openapi.yml
  format: yaml
  label: crob.at Reference API
  slug: crob-at-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-reference-api-openapi.yml
- filename: crob-at-teams-api-openapi.yml
  format: yaml
  label: crob.at Teams API
  slug: crob-at-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crob.at
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 21:56:23 2027 GMT
  host: crob.at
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: crob.at Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for crob.at, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: crob.at
provider_slug: crob-at
slug: crob-at-domain-security
source_filename: crob-at-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crob.at\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:56:23 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: crob.at\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crob-at/security/crob-at-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gaming
- Esports
- Pokemon
- Pokemon Showdown
- Team Building
- Content Rendering
- Developer Tools
- REST API
---
