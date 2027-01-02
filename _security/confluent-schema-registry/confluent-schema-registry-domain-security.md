---
api_specs:
- filename: confluent-schema-registry-compatibility-api-openapi.yml
  format: yaml
  label: Confluent Schema Registry Compatibility API
  slug: confluent-schema-registry-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confluent-schema-registry/openapi/confluent-schema-registry-compatibility-api-openapi.yml
- filename: confluent-schema-registry-mode-api-openapi.yml
  format: yaml
  label: Confluent Schema Registry Mode API
  slug: confluent-schema-registry-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confluent-schema-registry/openapi/confluent-schema-registry-mode-api-openapi.yml
- filename: confluent-schema-registry-schemas-api-openapi.yml
  format: yaml
  label: Confluent Schema Registry Schemas API
  slug: confluent-schema-registry-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confluent-schema-registry/openapi/confluent-schema-registry-schemas-api-openapi.yml
- filename: confluent-schema-registry-server-api-openapi.yml
  format: yaml
  label: Confluent Schema Registry Server API
  slug: confluent-schema-registry-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confluent-schema-registry/openapi/confluent-schema-registry-server-api-openapi.yml
- filename: confluent-schema-registry-subjects-api-openapi.yml
  format: yaml
  label: Confluent Schema Registry Subjects API
  slug: confluent-schema-registry-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confluent-schema-registry/openapi/confluent-schema-registry-subjects-api-openapi.yml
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
  domain: confluent.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar 14 07:15:10 2027 GMT
  host: www.confluent.io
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
- cert_expires: Jun  7 05:59:00 2027 GMT
  host: docs.confluent.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Confluent Schema Registry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Confluent Schema Registry, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Confluent Schema Registry
provider_slug: confluent-schema-registry
slug: confluent-schema-registry-domain-security
source_filename: confluent-schema-registry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.confluent.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 07:15:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.confluent.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 05:59:00 2027 GMT\n  hsts: false\ndomains:\n- domain: confluent.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/confluent-schema-registry/security/confluent-schema-registry-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache Kafka
- Avro
- Compatibility
- Confluent
- Data Governance
- Data Streaming
- JSON Schema
- Open Source
- Protobuf
- REST
- Schema Evolution
- Schema Registry
---
