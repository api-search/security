---
api_specs:
- filename: pixly-app-account-api-openapi.yml
  format: yaml
  label: Pixly Account API
  slug: pixly-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-account-api-openapi.yml
- filename: pixly-app-jobs-api-openapi.yml
  format: yaml
  label: Pixly Jobs API
  slug: pixly-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-jobs-api-openapi.yml
- filename: pixly-app-tools-api-openapi.yml
  format: yaml
  label: Pixly Tools API
  slug: pixly-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-tools-api-openapi.yml
- filename: pixly-app-uploads-api-openapi.yml
  format: yaml
  label: Pixly Uploads API
  slug: pixly-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-uploads-api-openapi.yml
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
  domain: pixly.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 29 21:36:01 2027 GMT
  host: pixly.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pixly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pixly
provider_slug: pixly-app
slug: pixly-app-domain-security
source_filename: pixly-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pixly.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:36:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pixly.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixly-app/security/pixly-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Virtual Staging
- Real Estate
- AI Design
- Floor Plan Software
- Video Tours
- Property Lines
- Real Estate Marketing
---
