---
api_specs:
- filename: reflect-execution-api-openapi.yml
  format: yaml
  label: Reflect Execution API
  slug: reflect-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflect/openapi/reflect-execution-api-openapi.yml
- filename: reflect-executions-api-openapi.yml
  format: yaml
  label: Reflect Executions API
  slug: reflect-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflect/openapi/reflect-executions-api-openapi.yml
- filename: reflect-tests-api-openapi.yml
  format: yaml
  label: Reflect Tests API
  slug: reflect-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflect/openapi/reflect-tests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reflect.run
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Feb 15 19:49:16 2027 GMT
  host: reflect.run
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: api.reflect.run
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Reflect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reflect, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Reflect
provider_slug: reflect
slug: reflect-domain-security
source_filename: reflect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reflect.run\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 19:49:16 2027 GMT\n  hsts: null\n- host: api.reflect.run\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: reflect.run\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reflect/security/reflect-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Testing
- Artificial Intelligence
- Automated Testing
- CI/CD
- Developer Tools
- End-to-End Testing
- QA
- Testing
---
