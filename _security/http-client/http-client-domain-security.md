---
api_specs:
- filename: http-client-openapi-generated.yml
  format: yaml
  label: JetBrains HTTP Client API
  slug: http-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/http-client/openapi/_ae-authored/http-client-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jetbrains.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - docusign
  - facebook
  - google
  - miro
  - openai
  - slack
hosts:
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: www.jetbrains.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 16:32:48 2027 GMT
  host: resources.jetbrains.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: JetBrains HTTP Client Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JetBrains HTTP Client, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: JetBrains HTTP Client
provider_slug: http-client
slug: http-client-domain-security
source_filename: http-client-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jetbrains.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: resources.jetbrains.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 16:32:48 2027 GMT\n  hsts: null\ndomains:\n- domain: jetbrains.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - facebook\n  - google\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/http-client/security/http-client-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Testing
- Clients
- Developer Tools
- HTTP Client
- IDE Extension
- IntelliJ
- JetBrains
- REST Client
---
