---
api_specs:
- filename: igli-app-conversions-api-openapi.yml
  format: yaml
  label: igli.app Conversions API
  slug: igli-app-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igli-app/openapi/igli-app-conversions-api-openapi.yml
- filename: igli-app-profiles-api-openapi.yml
  format: yaml
  label: igli.app Profiles API
  slug: igli-app-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igli-app/openapi/igli-app-profiles-api-openapi.yml
- filename: igli-app-webhooks-api-openapi.yml
  format: yaml
  label: igli.app Webhooks API
  slug: igli-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igli-app/openapi/igli-app-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: igli.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 15:22:37 2027 GMT
  host: www.igli.app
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
name: igli.app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for igli.app, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: igli.app
provider_slug: igli-app
slug: igli-app-domain-security
source_filename: igli-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.igli.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:22:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: igli.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/igli-app/security/igli-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Content Conversion
- Instagram
- LinkedIn
---
