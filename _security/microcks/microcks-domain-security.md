---
api_specs:
- filename: microcks-config-api-openapi.yml
  format: yaml
  label: Microcks Config API
  slug: microcks-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microcks/openapi/microcks-config-api-openapi.yml
- filename: microcks-job-api-openapi.yml
  format: yaml
  label: Microcks Job API
  slug: microcks-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microcks/openapi/microcks-job-api-openapi.yml
- filename: microcks-metrics-api-openapi.yml
  format: yaml
  label: Microcks Metrics API
  slug: microcks-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microcks/openapi/microcks-metrics-api-openapi.yml
- filename: microcks-mock-api-openapi.yml
  format: yaml
  label: Microcks Mock API
  slug: microcks-mock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microcks/openapi/microcks-mock-api-openapi.yml
- filename: microcks-resources-api-openapi.yml
  format: yaml
  label: Microcks Resources API
  slug: microcks-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microcks/openapi/microcks-resources-api-openapi.yml
- filename: microcks-test-api-openapi.yml
  format: yaml
  label: Microcks Test API
  slug: microcks-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microcks/openapi/microcks-test-api-openapi.yml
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
  domain: microcks.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 19:11:35 2027 GMT
  host: www.microcks.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 19:11:35 2027 GMT
  host: microcks.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Microcks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microcks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Microcks
provider_slug: microcks
slug: microcks-domain-security
source_filename: microcks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microcks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:11:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: microcks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:11:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microcks.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microcks/security/microcks-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- API Testing
- Cloud-Native
- DevOps
- Mocking
- Open Source
---
