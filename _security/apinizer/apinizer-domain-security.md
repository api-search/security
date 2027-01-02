---
api_specs:
- filename: apinizer-endpoints-api-openapi.yml
  format: yaml
  label: Apinizer Endpoints API
  slug: apinizer-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apinizer/openapi/apinizer-endpoints-api-openapi.yml
- filename: apinizer-gateways-api-openapi.yml
  format: yaml
  label: Apinizer Gateways API
  slug: apinizer-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apinizer/openapi/apinizer-gateways-api-openapi.yml
- filename: apinizer-monitoring-api-openapi.yml
  format: yaml
  label: Apinizer Monitoring API
  slug: apinizer-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apinizer/openapi/apinizer-monitoring-api-openapi.yml
- filename: apinizer-policies-api-openapi.yml
  format: yaml
  label: Apinizer Policies API
  slug: apinizer-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apinizer/openapi/apinizer-policies-api-openapi.yml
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
  domain: apinizer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 19 16:53:38 2027 GMT
  host: apinizer.com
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
- cert_expires: Feb  1 21:47:49 2027 GMT
  host: api.apinizer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apinizer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apinizer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Apinizer
provider_slug: apinizer
slug: apinizer-domain-security
source_filename: apinizer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apinizer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 16:53:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.apinizer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:47:49 2027 GMT\n  hsts: null\ndomains:\n- domain: apinizer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apinizer/security/apinizer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Gateway
- API Management
- API Monitoring
- API Security
- Policies
---
