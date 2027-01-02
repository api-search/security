---
api_specs:
- filename: wiremock-near-misses-api-openapi.yml
  format: yaml
  label: WireMock Near Misses API
  slug: wiremock-near-misses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiremock/openapi/wiremock-near-misses-api-openapi.yml
- filename: wiremock-recordings-api-openapi.yml
  format: yaml
  label: WireMock Recordings API
  slug: wiremock-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiremock/openapi/wiremock-recordings-api-openapi.yml
- filename: wiremock-requests-api-openapi.yml
  format: yaml
  label: WireMock Requests API
  slug: wiremock-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiremock/openapi/wiremock-requests-api-openapi.yml
- filename: wiremock-scenarios-api-openapi.yml
  format: yaml
  label: WireMock Scenarios API
  slug: wiremock-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiremock/openapi/wiremock-scenarios-api-openapi.yml
- filename: wiremock-stub-mappings-api-openapi.yml
  format: yaml
  label: WireMock Stub Mappings API
  slug: wiremock-stub-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiremock/openapi/wiremock-stub-mappings-api-openapi.yml
- filename: wiremock-system-api-openapi.yml
  format: yaml
  label: WireMock System API
  slug: wiremock-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiremock/openapi/wiremock-system-api-openapi.yml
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
  domain: wiremock.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: wiremock.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WireMock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WireMock, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: WireMock
provider_slug: wiremock
slug: wiremock-domain-security
source_filename: wiremock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wiremock.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wiremock.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wiremock/security/wiremock-domain-security.yml
summary_line: TLSv1.3
tags:
- API Mocking
- Mock Servers
- Mocking
- Platform
- Stubs
- Testing
---
