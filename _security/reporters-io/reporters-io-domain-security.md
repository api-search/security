---
api_specs:
- filename: reporters-io-account-api-openapi.yml
  format: yaml
  label: Reporters.io Account API
  slug: reporters-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-account-api-openapi.yml
- filename: reporters-io-metadata-api-openapi.yml
  format: yaml
  label: Reporters.io Metadata API
  slug: reporters-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-metadata-api-openapi.yml
- filename: reporters-io-outlets-api-openapi.yml
  format: yaml
  label: Reporters.io Outlets API
  slug: reporters-io-outlets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-outlets-api-openapi.yml
- filename: reporters-io-reporters-api-openapi.yml
  format: yaml
  label: Reporters.io Reporters API
  slug: reporters-io-reporters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-reporters-api-openapi.yml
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
  domain: reporters.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 17 10:59:27 2027 GMT
  host: reporters.io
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
name: Reporters.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reporters.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reporters.io
provider_slug: reporters-io
slug: reporters-io-domain-security
source_filename: reporters-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reporters.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 10:59:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: reporters.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reporters-io/security/reporters-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Journalism
- Database
- MCP
---
