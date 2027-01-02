---
api_specs:
- filename: golem-cloud-apidefinition-api-openapi.yml
  format: yaml
  label: Golem ApiDefinition API
  slug: golem-cloud-apidefinition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golem-cloud/openapi/golem-cloud-apidefinition-api-openapi.yml
- filename: golem-cloud-component-api-openapi.yml
  format: yaml
  label: Golem Component API
  slug: golem-cloud-component-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golem-cloud/openapi/golem-cloud-component-api-openapi.yml
- filename: golem-cloud-plugin-api-openapi.yml
  format: yaml
  label: Golem Plugin API
  slug: golem-cloud-plugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golem-cloud/openapi/golem-cloud-plugin-api-openapi.yml
- filename: golem-cloud-worker-api-openapi.yml
  format: yaml
  label: Golem Worker API
  slug: golem-cloud-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golem-cloud/openapi/golem-cloud-worker-api-openapi.yml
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
  domain: golem.cloud
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 19:33:46 2027 GMT
  host: www.golem.cloud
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
- cert_expires: Mar  5 00:00:16 2027 GMT
  host: learn.golem.cloud
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 19:45:02 2027 GMT
  host: release.api.golem.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Golem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Golem, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Golem
provider_slug: golem-cloud
slug: golem-cloud-domain-security
source_filename: golem-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.golem.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:33:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.golem.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:00:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: release.api.golem.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 19:45:02 2027 GMT\n  hsts: null\ndomains:\n- domain: golem.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/golem-cloud/security/golem-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Durable Computing
- Serverless
- WebAssembly
- Workers
- Agents
- Real-Time
---
