---
api_specs:
- filename: easycoexistence-com-automations-api-openapi.yml
  format: yaml
  label: easyCoexistence Automations API
  slug: easycoexistence-com-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-automations-api-openapi.yml
- filename: easycoexistence-com-connect-sessions-api-openapi.yml
  format: yaml
  label: easyCoexistence Connect sessions API
  slug: easycoexistence-com-connect-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-connect-sessions-api-openapi.yml
- filename: easycoexistence-com-events-api-openapi.yml
  format: yaml
  label: easyCoexistence Events API
  slug: easycoexistence-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-events-api-openapi.yml
- filename: easycoexistence-com-numbers-api-openapi.yml
  format: yaml
  label: easyCoexistence Numbers API
  slug: easycoexistence-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-numbers-api-openapi.yml
- filename: easycoexistence-com-posts-api-openapi.yml
  format: yaml
  label: easyCoexistence Posts API
  slug: easycoexistence-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-posts-api-openapi.yml
- filename: easycoexistence-com-social-channels-api-openapi.yml
  format: yaml
  label: easyCoexistence Social channels API
  slug: easycoexistence-com-social-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-social-channels-api-openapi.yml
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
  domain: easycoexistence.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 12:38:22 2027 GMT
  host: easycoexistence.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: easyCoexistence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for easyCoexistence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: easyCoexistence
provider_slug: easycoexistence-com
slug: easycoexistence-com-domain-security
source_filename: easycoexistence-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: easycoexistence.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 12:38:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: easycoexistence.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easycoexistence-com/security/easycoexistence-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- AI Integration
- MCP Server
- Automation
---
