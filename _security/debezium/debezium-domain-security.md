---
api_specs:
- filename: debezium-cluster-api-openapi.yml
  format: yaml
  label: Debezium Cluster API
  slug: debezium-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debezium/openapi/debezium-cluster-api-openapi.yml
- filename: debezium-connectors-api-openapi.yml
  format: yaml
  label: Debezium Connectors API
  slug: debezium-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debezium/openapi/debezium-connectors-api-openapi.yml
- filename: debezium-offsets-api-openapi.yml
  format: yaml
  label: Debezium Offsets API
  slug: debezium-offsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debezium/openapi/debezium-offsets-api-openapi.yml
- filename: debezium-plugins-api-openapi.yml
  format: yaml
  label: Debezium Plugins API
  slug: debezium-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debezium/openapi/debezium-plugins-api-openapi.yml
- filename: debezium-tasks-api-openapi.yml
  format: yaml
  label: Debezium Tasks API
  slug: debezium-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debezium/openapi/debezium-tasks-api-openapi.yml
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
  domain: debezium.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 22:34:37 2027 GMT
  host: debezium.io
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Debezium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Debezium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Debezium
provider_slug: debezium
slug: debezium-domain-security
source_filename: debezium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: debezium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:34:37 2027 GMT\n  hsts: false\ndomains:\n- domain: debezium.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/debezium/security/debezium-domain-security.yml
summary_line: TLSv1.3
tags:
- Apache Kafka
- Change Data Capture
- Database
- Event Streaming
- Open Source
---
