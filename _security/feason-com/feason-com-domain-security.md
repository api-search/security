---
api_specs:
- filename: feason-com-context-api-openapi.yml
  format: yaml
  label: Feason Context API
  slug: feason-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feason-com/openapi/feason-com-context-api-openapi.yml
- filename: feason-com-proof-api-openapi.yml
  format: yaml
  label: Feason Proof API
  slug: feason-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feason-com/openapi/feason-com-proof-api-openapi.yml
- filename: feason-com-well-known-api-openapi.yml
  format: yaml
  label: Feason .well Known API
  slug: feason-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feason-com/openapi/feason-com-well-known-api-openapi.yml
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
  domain: feason.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 03:26:59 2027 GMT
  host: feason.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 10:12:10 2027 GMT
  host: www.feason.com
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
name: Feason Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Feason, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Feason
provider_slug: feason-com
slug: feason-com-domain-security
source_filename: feason-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feason.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:26:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.feason.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 10:12:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: feason.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feason-com/security/feason-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Scripture
- Courses
- Christian History
- Fellowship
- Prayer
---
