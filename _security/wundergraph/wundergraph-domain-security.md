---
api_specs:
- filename: wundergraph-analytics-api-openapi.yml
  format: yaml
  label: WunderGraph Analytics API
  slug: wundergraph-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-analytics-api-openapi.yml
- filename: wundergraph-api-keys-api-openapi.yml
  format: yaml
  label: WunderGraph API Keys API
  slug: wundergraph-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-api-keys-api-openapi.yml
- filename: wundergraph-feature-flags-api-openapi.yml
  format: yaml
  label: WunderGraph Feature Flags API
  slug: wundergraph-feature-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-feature-flags-api-openapi.yml
- filename: wundergraph-feature-subgraphs-api-openapi.yml
  format: yaml
  label: WunderGraph Feature Subgraphs API
  slug: wundergraph-feature-subgraphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-feature-subgraphs-api-openapi.yml
- filename: wundergraph-federated-graphs-api-openapi.yml
  format: yaml
  label: WunderGraph Federated Graphs API
  slug: wundergraph-federated-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-federated-graphs-api-openapi.yml
- filename: wundergraph-monographs-api-openapi.yml
  format: yaml
  label: WunderGraph Monographs API
  slug: wundergraph-monographs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-monographs-api-openapi.yml
- filename: wundergraph-namespaces-api-openapi.yml
  format: yaml
  label: WunderGraph Namespaces API
  slug: wundergraph-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-namespaces-api-openapi.yml
- filename: wundergraph-router-api-openapi.yml
  format: yaml
  label: WunderGraph Router API
  slug: wundergraph-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-router-api-openapi.yml
- filename: wundergraph-schema-contracts-api-openapi.yml
  format: yaml
  label: WunderGraph Schema Contracts API
  slug: wundergraph-schema-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-schema-contracts-api-openapi.yml
- filename: wundergraph-subgraphs-api-openapi.yml
  format: yaml
  label: WunderGraph Subgraphs API
  slug: wundergraph-subgraphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wundergraph/openapi/wundergraph-subgraphs-api-openapi.yml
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
  domain: wundergraph.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Feb 17 12:29:20 2027 GMT
  host: wundergraph.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  5 20:40:52 2027 GMT
  host: cosmo-docs.wundergraph.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 17:10:13 2027 GMT
  host: cosmo-cp.wundergraph.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WunderGraph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WunderGraph, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WunderGraph
provider_slug: wundergraph
slug: wundergraph-domain-security
source_filename: wundergraph-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wundergraph.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 12:29:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cosmo-docs.wundergraph.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:40:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cosmo-cp.wundergraph.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:10:13 2027 GMT\n  hsts: null\ndomains:\n- domain: wundergraph.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wundergraph/security/wundergraph-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Federation
- GraphQL
- Management
- Schema Registry
- API Gateway
- Observability
- Agents
- Developer Tools
---
