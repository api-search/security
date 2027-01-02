---
api_specs:
- filename: decodable-connections-api-openapi.yml
  format: yaml
  label: Decodable Connections API
  slug: decodable-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decodable/openapi/decodable-connections-api-openapi.yml
- filename: decodable-pipelines-api-openapi.yml
  format: yaml
  label: Decodable Pipelines API
  slug: decodable-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decodable/openapi/decodable-pipelines-api-openapi.yml
- filename: decodable-resources-api-openapi.yml
  format: yaml
  label: Decodable Resources API
  slug: decodable-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decodable/openapi/decodable-resources-api-openapi.yml
- filename: decodable-secrets-api-openapi.yml
  format: yaml
  label: Decodable Secrets API
  slug: decodable-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decodable/openapi/decodable-secrets-api-openapi.yml
- filename: decodable-streams-api-openapi.yml
  format: yaml
  label: Decodable Streams API
  slug: decodable-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decodable/openapi/decodable-streams-api-openapi.yml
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
  domain: decodable.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 12:09:09 2027 GMT
  host: www.decodable.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 14 06:26:59 2027 GMT
  host: docs.decodable.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: <account>.api.decodable.co
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Decodable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Decodable, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Decodable
provider_slug: decodable
slug: decodable-domain-security
source_filename: decodable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.decodable.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 12:09:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.decodable.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 06:26:59 2027 GMT\n  hsts: false\n- host: <account>.api.decodable.co\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: decodable.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/decodable/security/decodable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Stream Processing
- Apache Flink
- Debezium
- Real-Time Data
- Data Pipeline
- Change Data Capture
---
