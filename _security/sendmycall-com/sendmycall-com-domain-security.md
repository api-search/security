---
api_specs:
- filename: sendmycall-com-coverage-api-openapi.yml
  format: yaml
  label: SendMyCall Coverage API
  slug: sendmycall-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmycall-com/openapi/sendmycall-com-coverage-api-openapi.yml
- filename: sendmycall-com-rates-api-openapi.yml
  format: yaml
  label: SendMyCall Rates API
  slug: sendmycall-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmycall-com/openapi/sendmycall-com-rates-api-openapi.yml
- filename: sendmycall-com-sendmycall-public-api-api-openapi.yml
  format: yaml
  label: SendMyCall SendMyCall Public API
  slug: sendmycall-com-sendmycall-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmycall-com/openapi/sendmycall-com-sendmycall-public-api-api-openapi.yml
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
  domain: sendmycall.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 18:41:03 2027 GMT
  host: sendmycall.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SendMyCall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SendMyCall, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SendMyCall
provider_slug: sendmycall-com
slug: sendmycall-com-domain-security
source_filename: sendmycall-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendmycall.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:41:03 2027 GMT\n  hsts: false\ndomains:\n- domain: sendmycall.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendmycall-com/security/sendmycall-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Telecommunications
- Virtual Phone Numbers
- Cloud PBX
- Business Communications
- Software-as-a-Service
---
