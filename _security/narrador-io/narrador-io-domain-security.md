---
api_specs:
- filename: narrador-io-account-api-openapi.yml
  format: yaml
  label: Narrador Account API
  slug: narrador-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrador-io/openapi/narrador-io-account-api-openapi.yml
- filename: narrador-io-narrador-files-api-openapi.yml
  format: yaml
  label: Narrador narrador files API
  slug: narrador-io-narrador-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrador-io/openapi/narrador-io-narrador-files-api-openapi.yml
- filename: narrador-io-narrador-x-api-openapi.yml
  format: yaml
  label: Narrador narrador X API
  slug: narrador-io-narrador-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrador-io/openapi/narrador-io-narrador-x-api-openapi.yml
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
  domain: narrador.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 07:15:27 2027 GMT
  host: narrador.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 07:15:22 2027 GMT
  host: api.narrador.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Narrador Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Narrador, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Narrador
provider_slug: narrador-io
slug: narrador-io-domain-security
source_filename: narrador-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: narrador.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 07:15:27 2027 GMT\n  hsts: false\n- host: api.narrador.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 07:15:22 2027 GMT\n  hsts: null\ndomains:\n- domain: narrador.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/narrador-io/security/narrador-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Text-to-Speech
- Audio
- Video
- Document Conversion
- X Posts
---
