---
api_specs:
- filename: pact-index-api-openapi.yml
  format: yaml
  label: Pact Index API
  slug: pact-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact/openapi/pact-index-api-openapi.yml
- filename: pact-pacticipants-api-openapi.yml
  format: yaml
  label: Pact Pacticipants API
  slug: pact-pacticipants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact/openapi/pact-pacticipants-api-openapi.yml
- filename: pact-pacts-api-openapi.yml
  format: yaml
  label: Pact Pacts API
  slug: pact-pacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact/openapi/pact-pacts-api-openapi.yml
- filename: pact-verifications-api-openapi.yml
  format: yaml
  label: Pact Verifications API
  slug: pact-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact/openapi/pact-verifications-api-openapi.yml
- filename: pact-webhooks-api-openapi.yml
  format: yaml
  label: Pact Webhooks API
  slug: pact-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact/openapi/pact-webhooks-api-openapi.yml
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
  domain: pact.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 00:13:46 2027 GMT
  host: pact.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 01:53:42 2027 GMT
  host: docs.pact.io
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
name: Pact Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pact, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Pact
provider_slug: pact
slug: pact-domain-security
source_filename: pact-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pact.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:13:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.pact.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:53:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pact.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pact/security/pact-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Contract Testing
- Open Source
- Testing
---
