---
api_specs:
- filename: centerbeam-sessions-api-openapi.yml
  format: yaml
  label: Centerbeam Voice AI SDK Sessions API
  slug: centerbeam-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centerbeam/openapi/centerbeam-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: centerbeam.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 16 00:42:33 2027 GMT
  host: centerbeam.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Centerbeam Voice AI SDK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Centerbeam Voice AI SDK, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Centerbeam Voice AI SDK
provider_slug: centerbeam
slug: centerbeam-domain-security
source_filename: centerbeam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: centerbeam.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 00:42:33 2027 GMT\n  hsts: false\ndomains:\n- domain: centerbeam.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/centerbeam/security/centerbeam-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Voice AI
- SDK
- Real-Time
- Multilingual
---
