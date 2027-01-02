---
api_specs:
- filename: scenaro-io-openapi-generated.yml
  format: yaml
  label: Scenaro API
  slug: scenaro-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scenaro-io/openapi/_ae-authored/scenaro-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scenaro.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jul 14 06:08:39 2027 GMT
  host: scenaro.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scenaro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scenaro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scenaro
provider_slug: scenaro-io
slug: scenaro-io-domain-security
source_filename: scenaro-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scenaro.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul 14 06:08:39 2027 GMT\n  hsts: false\ndomains:\n- domain: scenaro.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scenaro-io/security/scenaro-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI
- E-commerce
- Shopping Assistant
- Voice Interaction
---
