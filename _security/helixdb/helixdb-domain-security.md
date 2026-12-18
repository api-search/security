---
api_specs:
- filename: helixdb-cypher-api-openapi.yml
  format: yaml
  label: HelixDB Cypher API
  slug: helixdb-cypher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-cypher-api-openapi.yml
- filename: helixdb-health-api-openapi.yml
  format: yaml
  label: HelixDB Health API
  slug: helixdb-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-health-api-openapi.yml
- filename: helixdb-ontologies-api-openapi.yml
  format: yaml
  label: HelixDB Ontologies API
  slug: helixdb-ontologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-ontologies-api-openapi.yml
- filename: helixdb-queries-api-openapi.yml
  format: yaml
  label: HelixDB Queries API
  slug: helixdb-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-queries-api-openapi.yml
- filename: helixdb-sources-api-openapi.yml
  format: yaml
  label: HelixDB Sources API
  slug: helixdb-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-sources-api-openapi.yml
- filename: helixdb-sql-api-openapi.yml
  format: yaml
  label: HelixDB SQL API
  slug: helixdb-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-sql-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: helix-db.com
  spf: true
hosts:
- cert_expires: Jan 17 17:27:44 2027 GMT
  host: helix-db.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HelixDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HelixDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HelixDB
provider_slug: helixdb
slug: helixdb-domain-security
source_filename: helixdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: helix-db.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:27:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: helix-db.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helixdb/security/helixdb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Database
- Graph Database
- Vector Database
- AI Memory
- Business Intelligence
- Open Source
- AI Agents
---
