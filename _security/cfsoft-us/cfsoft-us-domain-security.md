---
api_specs:
- filename: cfsoft-us-batch-api-openapi.yml
  format: yaml
  label: cfsoft-us Batch API
  slug: cfsoft-us-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfsoft-us/openapi/cfsoft-us-batch-api-openapi.yml
- filename: cfsoft-us-check-api-openapi.yml
  format: yaml
  label: cfsoft-us Check API
  slug: cfsoft-us-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfsoft-us/openapi/cfsoft-us-check-api-openapi.yml
- filename: cfsoft-us-health-api-openapi.yml
  format: yaml
  label: cfsoft-us Health API
  slug: cfsoft-us-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfsoft-us/openapi/cfsoft-us-health-api-openapi.yml
- filename: cfsoft-us-report-api-openapi.yml
  format: yaml
  label: cfsoft-us Report API
  slug: cfsoft-us-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfsoft-us/openapi/cfsoft-us-report-api-openapi.yml
- filename: cfsoft-us-well-known-api-openapi.yml
  format: yaml
  label: cfsoft-us .well Known API
  slug: cfsoft-us-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfsoft-us/openapi/cfsoft-us-well-known-api-openapi.yml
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
  domain: cfsoft.us
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 20:21:27 2027 GMT
  host: cfsoft.us
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  8 20:21:27 2027 GMT
  host: enforcement.cfsoft.us
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  8 08:50:36 2027 GMT
  host: packages.cfsoft.us
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: cfsoft-us Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for cfsoft-us, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: cfsoft-us
provider_slug: cfsoft-us
slug: cfsoft-us-domain-security
source_filename: cfsoft-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cfsoft.us\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:21:27 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: enforcement.cfsoft.us\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:21:27 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: packages.cfsoft.us\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:50:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: cfsoft.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n\
  \  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cfsoft-us/security/cfsoft-us-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Finance
- Legal
---
