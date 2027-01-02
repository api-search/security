---
api_specs:
- filename: trezalabs-com-account-api-openapi.yml
  format: yaml
  label: Treza Account API
  slug: trezalabs-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-account-api-openapi.yml
- filename: trezalabs-com-billing-api-openapi.yml
  format: yaml
  label: Treza Billing API
  slug: trezalabs-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-billing-api-openapi.yml
- filename: trezalabs-com-pipelines-api-openapi.yml
  format: yaml
  label: Treza Pipelines API
  slug: trezalabs-com-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-pipelines-api-openapi.yml
- filename: trezalabs-com-tools-api-openapi.yml
  format: yaml
  label: Treza Tools API
  slug: trezalabs-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-tools-api-openapi.yml
- filename: trezalabs-com-x402-api-openapi.yml
  format: yaml
  label: Treza X402 API
  slug: trezalabs-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-x402-api-openapi.yml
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
  domain: trezalabs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 27 14:59:20 2027 GMT
  host: trezalabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 06:24:48 2027 GMT
  host: www.trezalabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Treza Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Treza, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Treza
provider_slug: trezalabs-com
slug: trezalabs-com-domain-security
source_filename: trezalabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trezalabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 14:59:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.trezalabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:24:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trezalabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trezalabs-com/security/trezalabs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video
- Generative Media
- Platform
- Automation
---
