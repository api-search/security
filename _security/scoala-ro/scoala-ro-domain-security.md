---
api_specs:
- filename: scoala-ro-client-api-openapi.yml
  format: yaml
  label: SuperȘcoala Client API
  slug: scoala-ro-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoala-ro/openapi/scoala-ro-client-api-openapi.yml
- filename: scoala-ro-public-api-openapi.yml
  format: yaml
  label: SuperȘcoala Public API
  slug: scoala-ro-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoala-ro/openapi/scoala-ro-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scoala.ro
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 08:44:23 2027 GMT
  host: scoala.ro
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SuperȘcoala Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuperȘcoala, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SuperȘcoala
provider_slug: scoala-ro
slug: scoala-ro-domain-security
source_filename: scoala-ro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scoala.ro\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 08:44:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scoala.ro\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scoala-ro/security/scoala-ro-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Education
- Platform
- Romania
- Video Lessons
- Interactive
---
