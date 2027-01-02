---
api_specs:
- filename: itseasy-co-core-openapi-generated.yml
  format: yaml
  label: Easy core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itseasy-co/openapi/_ae-authored/itseasy-co-core-openapi-generated.yml
- filename: itseasy-co-reference-openapi-generated.yml
  format: yaml
  label: Easy reference API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itseasy-co/openapi/_ae-authored/itseasy-co-reference-openapi-generated.yml
- filename: itseasy-co-sdks-openapi-generated.yml
  format: yaml
  label: Easy SDKs API
  slug: sdks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itseasy-co/openapi/_ae-authored/itseasy-co-sdks-openapi-generated.yml
- filename: itseasy-co-treasury-openapi-generated.yml
  format: yaml
  label: Easy Treasury API
  slug: treasury-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itseasy-co/openapi/_ae-authored/itseasy-co-treasury-openapi-generated.yml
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
  domain: itseasy.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 07:04:55 2027 GMT
  host: itseasy.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 12:47:23 2027 GMT
  host: docs.itseasy.co
  hsts: true
  hsts_max_age: 63072000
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
name: Easy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Easy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Easy
provider_slug: itseasy-co
slug: itseasy-co-domain-security
source_filename: itseasy-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: itseasy.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:04:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.itseasy.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:47:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: itseasy.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itseasy-co/security/itseasy-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Processor
- Self-Custody
- Cashback
- Invoicing
- Subscription
- Analytics
---
