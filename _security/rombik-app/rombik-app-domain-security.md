---
api_specs:
- filename: rombik-app-cli-api-openapi.yml
  format: yaml
  label: rombik Cli API
  slug: rombik-app-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-cli-api-openapi.yml
- filename: rombik-app-me-api-openapi.yml
  format: yaml
  label: rombik Me API
  slug: rombik-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-me-api-openapi.yml
- filename: rombik-app-oauth-api-openapi.yml
  format: yaml
  label: rombik OAuth API
  slug: rombik-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-oauth-api-openapi.yml
- filename: rombik-app-openapi-json-api-openapi.yml
  format: yaml
  label: rombik Openapi.json API
  slug: rombik-app-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-openapi-json-api-openapi.yml
- filename: rombik-app-products-api-openapi.yml
  format: yaml
  label: rombik Products API
  slug: rombik-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-products-api-openapi.yml
- filename: rombik-app-r-api-openapi.yml
  format: yaml
  label: rombik R API
  slug: rombik-app-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-r-api-openapi.yml
- filename: rombik-app-render-api-openapi.yml
  format: yaml
  label: rombik Render API
  slug: rombik-app-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-render-api-openapi.yml
- filename: rombik-app-rombik-format-md-api-openapi.yml
  format: yaml
  label: rombik Rombik Format.md API
  slug: rombik-app-rombik-format-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-rombik-format-md-api-openapi.yml
- filename: rombik-app-skill-md-api-openapi.yml
  format: yaml
  label: rombik Skill.md API
  slug: rombik-app-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-skill-md-api-openapi.yml
- filename: rombik-app-top-up-api-openapi.yml
  format: yaml
  label: rombik Top Up API
  slug: rombik-app-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-top-up-api-openapi.yml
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
  domain: rombik.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 15:50:12 2027 GMT
  host: rombik.app
  hsts: false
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
name: rombik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for rombik, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: rombik
provider_slug: rombik-app
slug: rombik-app-domain-security
source_filename: rombik-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rombik.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:50:12 2027 GMT\n  hsts: false\ndomains:\n- domain: rombik.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rombik-app/security/rombik-app-domain-security.yml
summary_line: TLSv1.3
tags:
- CLI
- Telegram Bot
---
