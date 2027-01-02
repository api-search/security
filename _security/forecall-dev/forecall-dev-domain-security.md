---
api_specs:
- filename: forecall-dev-evaluations-api-openapi.yml
  format: yaml
  label: forecall-dev Evaluations API
  slug: forecall-dev-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecall-dev/openapi/forecall-dev-evaluations-api-openapi.yml
- filename: forecall-dev-me-api-openapi.yml
  format: yaml
  label: forecall-dev Me API
  slug: forecall-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecall-dev/openapi/forecall-dev-me-api-openapi.yml
- filename: forecall-dev-servers-api-openapi.yml
  format: yaml
  label: forecall-dev Servers API
  slug: forecall-dev-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecall-dev/openapi/forecall-dev-servers-api-openapi.yml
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
  domain: forecall.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 11:06:21 2027 GMT
  host: forecall.dev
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
- cert_expires: Feb 27 08:58:35 2027 GMT
  host: api.forecall.dev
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
name: forecall-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for forecall-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: forecall-dev
provider_slug: forecall-dev
slug: forecall-dev-domain-security
source_filename: forecall-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forecall.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 11:06:21 2027 GMT\n  hsts: false\n- host: api.forecall.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:58:35 2027 GMT\n  hsts: null\ndomains:\n- domain: forecall.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forecall-dev/security/forecall-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Static Linter
- Description Scoring
- Failure Records
---
