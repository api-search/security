---
api_specs:
- filename: magicmaster-pro-agents-api-openapi.yml
  format: yaml
  label: Magic Master Agents API
  slug: magicmaster-pro-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-agents-api-openapi.yml
- filename: magicmaster-pro-auth-api-openapi.yml
  format: yaml
  label: Magic Master Auth API
  slug: magicmaster-pro-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-auth-api-openapi.yml
- filename: magicmaster-pro-health-api-openapi.yml
  format: yaml
  label: Magic Master Health API
  slug: magicmaster-pro-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-health-api-openapi.yml
- filename: magicmaster-pro-mastering-api-openapi.yml
  format: yaml
  label: Magic Master Mastering API
  slug: magicmaster-pro-mastering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-mastering-api-openapi.yml
- filename: magicmaster-pro-presets-api-openapi.yml
  format: yaml
  label: Magic Master Presets API
  slug: magicmaster-pro-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-presets-api-openapi.yml
- filename: magicmaster-pro-tokens-api-openapi.yml
  format: yaml
  label: Magic Master Tokens API
  slug: magicmaster-pro-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-tokens-api-openapi.yml
- filename: magicmaster-pro-version-api-openapi.yml
  format: yaml
  label: Magic Master Version API
  slug: magicmaster-pro-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicmaster-pro/openapi/magicmaster-pro-version-api-openapi.yml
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
  domain: magicmaster.pro
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 05:26:13 2027 GMT
  host: magicmaster.pro
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Magic Master Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magic Master, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Magic Master
provider_slug: magicmaster-pro
slug: magicmaster-pro-domain-security
source_filename: magicmaster-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: magicmaster.pro\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 05:26:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: magicmaster.pro\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magicmaster-pro/security/magicmaster-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Audio
- Artificial Intelligence
- Mastering
- Online Service
- Free
---
