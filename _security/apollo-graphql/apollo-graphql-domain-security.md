---
api_specs:
- filename: apollo-graphql-openapi-generated.yml
  format: yaml
  label: Apollo GraphQL API
  slug: apollo-graphql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-graphql/openapi/_ae-authored/apollo-graphql-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: apollographql.com
  spf: true
hosts:
- cert_expires: Feb  9 12:55:24 2027 GMT
  host: www.apollographql.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 19 14:49:06 2027 GMT
  host: auth.apollographql.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apollo GraphQL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apollo GraphQL, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apollo GraphQL
provider_slug: apollo-graphql
slug: apollo-graphql-domain-security
source_filename: apollo-graphql-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apollographql.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:55:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: auth.apollographql.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:49:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apollographql.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apollo-graphql/security/apollo-graphql-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Orchestration
- Clients
- Connectors
- Federation
- Graph
- GraphQL
- Router
- Schema Registry
- Supergraph
---
