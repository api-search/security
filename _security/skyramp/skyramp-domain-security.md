---
api_specs:
- filename: skyramp-openapi-generated.yml
  format: yaml
  label: Skyramp API
  slug: skyramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyramp/openapi/_ae-authored/skyramp-openapi-generated.yml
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
  domain: skyramp.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 02:24:53 2027 GMT
  host: skyramp.dev
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 00:32:29 2027 GMT
  host: docs.skyramp.dev
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 00:48:53 2027 GMT
  host: demoshop.skyramp.dev
  hsts: true
  hsts_max_age: 2592000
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
name: Skyramp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skyramp, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Skyramp
provider_slug: skyramp
slug: skyramp-domain-security
source_filename: skyramp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skyramp.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:24:53 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.skyramp.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 00:32:29 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: demoshop.skyramp.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:48:53 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: skyramp.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skyramp/security/skyramp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Testing
- Developer Tools
- Automation
---
