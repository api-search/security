---
api_specs:
- filename: elopstudio-com-api-openapi.json
  format: json
  label: AI Wave API API
  slug: ai-wave-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elopstudio-com/openapi/_original/elopstudio-com-api-openapi.json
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
  domain: elopstudio.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 30 12:29:05 2027 GMT
  host: elopstudio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 19:49:14 2027 GMT
  host: aiwave.elopstudio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ELOP Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ELOP Studio, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ELOP Studio
provider_slug: elopstudio-com
slug: elopstudio-com-domain-security
source_filename: elopstudio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elopstudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:29:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aiwave.elopstudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:49:14 2027 GMT\n  hsts: false\ndomains:\n- domain: elopstudio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elopstudio-com/security/elopstudio-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Studio
- App Development
- Web Development
- Flutter
- TypeScript
---
