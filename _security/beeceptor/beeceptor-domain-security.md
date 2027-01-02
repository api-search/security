---
api_specs:
- filename: beeceptor-endpoint-settings-api-openapi.yml
  format: yaml
  label: Beeceptor Endpoint Settings API
  slug: beeceptor-endpoint-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeceptor/openapi/beeceptor-endpoint-settings-api-openapi.yml
- filename: beeceptor-mock-rules-api-openapi.yml
  format: yaml
  label: Beeceptor Mock Rules API
  slug: beeceptor-mock-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeceptor/openapi/beeceptor-mock-rules-api-openapi.yml
- filename: beeceptor-request-history-api-openapi.yml
  format: yaml
  label: Beeceptor Request History API
  slug: beeceptor-request-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeceptor/openapi/beeceptor-request-history-api-openapi.yml
- filename: beeceptor-state-store-api-openapi.yml
  format: yaml
  label: Beeceptor State Store API
  slug: beeceptor-state-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeceptor/openapi/beeceptor-state-store-api-openapi.yml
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
  domain: beeceptor.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 24 20:21:47 2027 GMT
  host: beeceptor.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 19:27:04 2027 GMT
  host: app.beeceptor.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 08:57:03 2027 GMT
  host: api.beeceptor.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Beeceptor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beeceptor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Beeceptor
provider_slug: beeceptor
slug: beeceptor-domain-security
source_filename: beeceptor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beeceptor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 20:21:47 2027 GMT\n  hsts: false\n- host: app.beeceptor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:27:04 2027 GMT\n  hsts: false\n- host: api.beeceptor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 08:57:03 2027 GMT\n  hsts: null\ndomains:\n- domain: beeceptor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beeceptor/security/beeceptor-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- API Mocking
- Automation
- Debugging
- HTTP Proxy
- Integration
- Mock Servers
- Platform
- Testing
- Webhook
---
