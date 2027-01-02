---
api_specs:
- filename: reqres-agent-sandbox-api-openapi.yml
  format: yaml
  label: ReqRes Agent Sandbox API
  slug: reqres-agent-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqres/openapi/reqres-agent-sandbox-api-openapi.yml
- filename: reqres-app-users-api-openapi.yml
  format: yaml
  label: ReqRes App Users API
  slug: reqres-app-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqres/openapi/reqres-app-users-api-openapi.yml
- filename: reqres-authentication-api-openapi.yml
  format: yaml
  label: ReqRes Authentication API
  slug: reqres-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqres/openapi/reqres-authentication-api-openapi.yml
- filename: reqres-collections-api-openapi.yml
  format: yaml
  label: ReqRes Collections API
  slug: reqres-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqres/openapi/reqres-collections-api-openapi.yml
- filename: reqres-custom-endpoints-api-openapi.yml
  format: yaml
  label: ReqRes Custom Endpoints API
  slug: reqres-custom-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqres/openapi/reqres-custom-endpoints-api-openapi.yml
- filename: reqres-legacy-api-openapi.yml
  format: yaml
  label: ReqRes Legacy API
  slug: reqres-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqres/openapi/reqres-legacy-api-openapi.yml
- filename: reqres-getting-started-api-openapi.yml
  format: yaml
  label: ReqRes Getting started API
  slug: reqres-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqres/openapi/reqres-getting-started-api-openapi.yml
- filename: reqres-payments-sandbox-api-openapi.yml
  format: yaml
  label: ReqRes Payments Sandbox API
  slug: reqres-payments-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqres/openapi/reqres-payments-sandbox-api-openapi.yml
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
  domain: reqres.in
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 12:59:43 2027 GMT
  host: reqres.in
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ReqRes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReqRes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ReqRes
provider_slug: reqres
slug: reqres-domain-security
source_filename: reqres-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reqres.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 12:59:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: reqres.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reqres/security/reqres-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Development
- Testing
- Prototyping
- Fake API
- REST
- Agent Sandbox
---
