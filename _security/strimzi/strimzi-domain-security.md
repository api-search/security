---
api_specs:
- filename: strimzi-consumer-api-openapi.yml
  format: yaml
  label: Strimzi Consumer API
  slug: strimzi-consumer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strimzi/openapi/strimzi-consumer-api-openapi.yml
- filename: strimzi-producer-api-openapi.yml
  format: yaml
  label: Strimzi Producer API
  slug: strimzi-producer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strimzi/openapi/strimzi-producer-api-openapi.yml
- filename: strimzi-seek-api-openapi.yml
  format: yaml
  label: Strimzi Seek API
  slug: strimzi-seek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strimzi/openapi/strimzi-seek-api-openapi.yml
- filename: strimzi-topics-api-openapi.yml
  format: yaml
  label: Strimzi Topics API
  slug: strimzi-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strimzi/openapi/strimzi-topics-api-openapi.yml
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
  domain: strimzi.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 05:46:05 2027 GMT
  host: strimzi.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Strimzi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Strimzi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Strimzi
provider_slug: strimzi
slug: strimzi-domain-security
source_filename: strimzi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: strimzi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 05:46:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: strimzi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strimzi/security/strimzi-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Kafka
- Kubernetes
- Messaging
- Operator
- Streaming
---
