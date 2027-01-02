---
api_specs:
- filename: autifyhq-autify-cli-api-openapi.yml
  format: yaml
  label: Autifyhq Autify Cli API
  slug: autifyhq-autify-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autifyhq/openapi/autifyhq-autify-cli-api-openapi.yml
- filename: autifyhq-default-api-openapi.yml
  format: yaml
  label: Autifyhq ~ API
  slug: autifyhq-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autifyhq/openapi/autifyhq-default-api-openapi.yml
- filename: autifyhq-payload-api-openapi.yml
  format: yaml
  label: Autifyhq Payload API
  slug: autifyhq-payload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autifyhq/openapi/autifyhq-payload-api-openapi.yml
- filename: autifyhq-projects-api-openapi.yml
  format: yaml
  label: Autifyhq Projects API
  slug: autifyhq-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autifyhq/openapi/autifyhq-projects-api-openapi.yml
- filename: autifyhq-workspaces-api-openapi.yml
  format: yaml
  label: Autifyhq Workspaces API
  slug: autifyhq-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autifyhq/openapi/autifyhq-workspaces-api-openapi.yml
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
  domain: autify.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  8 00:51:05 2027 GMT
  host: autify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 20:09:49 2027 GMT
  host: helpcenter.autify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Autifyhq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autifyhq, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Autifyhq
provider_slug: autifyhq
slug: autifyhq-domain-security
source_filename: autifyhq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 00:51:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: helpcenter.autify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:09:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: autify.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autifyhq/security/autifyhq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Testing
- Automation
- Software-as-a-Service
---
