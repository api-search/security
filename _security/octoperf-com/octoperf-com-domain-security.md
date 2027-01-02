---
api_specs:
- filename: octoperf-com-administration-openapi-generated.yml
  format: yaml
  label: OctoPerf Overview API
  slug: administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoperf-com/openapi/_ae-authored/octoperf-com-administration-openapi-generated.yml
- filename: octoperf-com-core-openapi-generated.yml
  format: yaml
  label: OctoPerf core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoperf-com/openapi/_ae-authored/octoperf-com-core-openapi-generated.yml
- filename: octoperf-com-runtime-openapi-generated.yml
  format: yaml
  label: OctoPerf Runtime API
  slug: runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoperf-com/openapi/_ae-authored/octoperf-com-runtime-openapi-generated.yml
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
  domain: octoperf.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
hosts:
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: octoperf.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 07:48:30 2027 GMT
  host: api.octoperf.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OctoPerf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OctoPerf, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OctoPerf
provider_slug: octoperf-com
slug: octoperf-com-domain-security
source_filename: octoperf-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: octoperf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.octoperf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:48:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: octoperf.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/octoperf-com/security/octoperf-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Performance Testing
- Software-as-a-Service
- On-Premises
- Load Testing
- JMeter
- k6
---
